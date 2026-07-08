Dynmap is a Google Maps-like map for your Minecraft server that can be viewed in a browser. Easy to set up when making use of Dynmap's integrated webserver which works out-of-the-box, while also available to be integrated into existing websites running on Apache and the like. Dynmap can render your worlds using different renderers, some suitable for performance, some for high detail.

Supported for Minecraft 1.14.4+ on Spigot and Forge, and works with forks like Paper and SpongeForge. test

The original project was developed for hMod by k-zed.


**Quick Links**- [Bukkit Plugin](https://dev.bukkit.org/projects/dynmap) - [Forge Mod](https://minecraft.curseforge.com/projects/dynmapforge) + [BlockScan](http://dynmap.us/builds/DynmapBlockScan/) - [Latest Builds](http://dynmap.us/builds/)


# Contact #
* [Discord](https://discord.gg/52pqBpw)
* [Dynmap Subreddit](https://www.reddit.com/r/Dynmap/)
* [Minecraft Forums](https://www.minecraftforum.net/forums/mapping-and-modding-java-edition/minecraft-mods/1286593-dynmap-dynamic-web-based-maps-for-minecraft)
<!-- * IRC: irc://irc.esper.net/#dynmap ([via web](http://webchat.esper.net/?nick=Webuser&channels=dynmap&prompt=0)) -->

# For users #

* [Setting up without the Internal Web Server](https://github.com/webbukkit/dynmap/wiki/External-Webserver-Basics)
* [Setting up the Dynamic Map plugin under Linux](https://github.com/webbukkit/dynmap/wiki/Installation-Setup-of-Dynmap-on-Linux)
* [[Setting up the Dynamic Map plugin under Windows]]
* [[Setting up Dynmap through hosting services]]
* [[Configuration.txt]]
    + [[Base Plugin Settings]]
    + [[Component Configuration]]
    + [[World and Template Settings]]
    + [[HD Map Configuration]]
    + [[Support for MinecraftForge based mods]]
    + [[Support for Minecraft Servers other than CraftBukkit]]
* [[Commands]]
    + [[Configuring Maps and Worlds using dmap]]
* [[Permissions]]
    + [[Web UI Login Support and Permissions]]
* [[Web UI Parameters]]
* [[Using Markers]]
* [[Custom Block Definitions]]
* [[Exporting World Data in Wavefront OBJ Format]]

# For developers #
The dynmap project consists of multiple components that have been divided to allow for support of multiple server platforms, as well as allowing our 'published API' to be more clearly expressed.  The components needed to build 'dynmap' (the Dynmap plugin for Bukkit) are the following (in the order they need to be built):

* [DynmapCoreAPI](https://github.com/webbukkit/DynmapCoreAPI) - this is the platform neutral API for Dynmap: plugin writers can use this to interface with Dynmap on any platform (by casting the Plugin instance for the dynmap plugin to 'org.dynmap.DynmapCoreAPI').

* [DynmapCore](https://github.com/webbukkit/DynmapCore) - this is the server-neutral core of Dynmap: nearly all the web and rendering logic for Dynmap is here (as much of it as we can put in).  The build results here are not runnable - they're input to the 'dynmap' component build and others (e.g. 'DynmapSpout', which is for the Spout server).

* [dynmap-api](https://github.com/webbukkit/dynmap-api) - this is the Bukkit-specific API library for Dynmap - it defines the org.dynmap.DynmapAPI interface, which includes Bukkit-specific calls.  As with the DynmapCoreAPI (which DynmapAPI extends), take the Plugin instance for 'dynmap' and cast it to org.dynmap.DynmapAPI to access the published interfaces.

* [dynmap](https://github.com/webbukkit/dynmap) - this component builds the actual dynmap-for-Bukkit deliverable, and only includes code which cannot be made server-neutral.

[[How to compile Dynmap]]