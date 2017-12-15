This is not part of the master branch. Plugin development is not publicly available yet. You must build the ILEditor `pluginsystem` for plugins to work. You can find `ILEditorPlugin.dll` in there.

## Plugin information

ILEditor allows basic plugin development to extend the IDE. Plugins are event based - e.g. when the user interacts with parts of the IDE, it triggers a method in your plugin. 

### Internal fields

* `Dictionary<string, string> Config` - Used to store information about your plugin. ILEditor will create a new Dictionary object for you when initialised.
* `string Name` - The internal name of your plugin.
* `string DisplayName` - The display name of your plugin.
* `bool IsTool` - If true, your plugin will show up in the Toolbox with the `DisplayName`.

### Events

#### `void Initialize`

This event is triggered when your plugin is loaded by ILEditor. This should be used to load config from an external file.

#### `UserControl OnPluginSelected`

This event is triggered when your plugin is selected in the ILEditor Toolbox. Returning a `UserControl` will load it as a tab in ILEditor. If you do not want to load a tab, return `null`

#### `bool OnMemberDownloading(string Lib, string Spf, string Mbr, string Ext)`

This event is triggered before any member starts downloading. Returning true will stop ILEditor from downloading the member, allowing your plugin to take control. False will tell ILEditor to continue downloading the member. The library, SPF, member and member extension will be passed to the event.

#### `UserControl OnMemberOpening(string Lib, string Spf, string Mbr, string Ext)`

This event is triggered before any member is opening. Returning a `UserControl` will load it as a tab in ILEditor. If you to open the member as normal (in a source editor), return `null`. The library, SPF, member and member extension will be passed to the event.

## Creating the plugin (VS2017)

1. Create a new Class Library (.NET Framework)
2. Add a reference to `ILEditorPlugin.dll` & `System.Windows.Forms` (found in Assemblies)
3. Open up the default class to your DLL (usually `Class1.cs`)
4. Rename the file and class name to the name of your plugin (`Class1.cs` -> `MyPlugin.cs`, `Class1` -> `MyPlugin`)
5. Make it so your plugin inherits `ILEditorPlugin.Plugin`
6. Use Visual Studio to implement the interface:

![](https://i.imgur.com/RqgikSA.png)

7. Make sure the plugin does not throw `NotImplementedException` e.g. use this template, but with your plugin name:

```c#
using System.Collections.Generic;
using System.Windows.Forms;

namespace MyPlugin
{
    public class MyPlugin : ILEditorPlugin.Plugin
    {
        public Dictionary<string, string> Config { get; set; }

        public string Name => "MyPlugin";

        public string DisplayName => "My Awesome Plugin";

        public bool IsTool => true;

        public void Initialize()
        {
            //Do something when the plugin loads.
        }

        public bool OnMemberDownloading(string Lib, string Spf, string Mbr, string Ext)
        {
            //Yes, download the member as expected.
            return false;
        }

        public UserControl OnMemberOpening(string Lib, string Spf, string Mbr, string Ext)
        {
            //Open the member as expected.
            return null;
        }

        public UserControl OnPluginSelected()
        {
            MessageBox.Show("Hello! My plugin is " + this.DisplayName);
            return null;
        }
    }
}
```

8. To build, use Ctrl+Shift+B - the Output window will show where the `.dll` has been created.
9. In the output directory, you only need to copy `MyPlugin.dll` and any `.dll` files your plugin depends on - you do not need to copy `ILEditorPlugin.dll`.
10. Copy the required `.dll` files to the plugins directory: `%ProgramData%\ileditor\plugins\`
11. Launch ILEditor and hopefully your plugin is appearing in the Toolbox.