This page introduce how I re-pack BallanceModLoaderPlus distrubuted package.

# Principle

The core principle of re-packing is making sure the re-packed package have similar layout with Gamepiaynmo/BallanceModLoader. Thus almost developers can migrate to BallanceModLoaderPlus without too much pain.  
Also because BMLP distribution only contain BMLP self. It doesn't including any dependency libraries. I will add them when re-packing BMLP. For eaxmple, the Virtools SDK files, which is available in BallanceModLoader distrubution but not exist in BallanceModLoaderPlus distrubution.

# Original BMLP Package Layout

Before we talk about how I process the BMLP package, let we see the original layout of distributed BMLP package.

```
todo
```

# My Process

1. Remove `BuildingBlocks`.
1. Move all folders located in `ModLoader` to the parent folder of `ModLoader` and remove `ModLoader`, because we do not need a extra wrapper folder for our package.  
1. Remove following folders because they are the parts of runtime.
    * `Maps`
    * `Mods`
    * `TASRecords`
    * `Trails`
1. Remove `cmake` in `Lib` because we do not need CMake supports.
1. Next, download another doyaGu project, [Virtools-SDK-2.1](https://github.com/doyaGu/Virtools-SDK-2.1), which is the library for compiling BallanceModLoaderPlus. We need find correct version corresponding with this BMLP release package.
1. Create a folder `Virtools` in `Include/BMLPlus` and copy all files of `Include` folder located in Virtools-SDK-2.1 project.
1. Then copy 2 `lib` file of `Lib` folder of Virtools-SDK-2.1 project, to `Lib` folder of our BMLP package.

The final layout of package should be looked like this:

```
todo
```

