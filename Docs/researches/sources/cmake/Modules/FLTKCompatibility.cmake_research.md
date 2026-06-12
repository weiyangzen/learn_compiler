# Research: sources/cmake/Modules/FLTKCompatibility.cmake

## Purpose
This file is a tiny compatibility shim whose only job is to import `CheckIncludeFile` in an FLTK-related compatibility context.

## Important APIs/Data Structures
The entire implementation is a single `include(CheckIncludeFile)`. No local functions, macros, or variables are defined.

## Control Flow
Control flow is immediate and linear: the module is loaded and forwards to `CheckIncludeFile`.

## Dependencies
Its only dependency is the built-in `CheckIncludeFile` module.

## Integration Points
Any consumer including `FLTKCompatibility.cmake` effectively gains access to the `check_include_file()` capability through this shim. The file is acting as a historical alias rather than a full module in its own right.

## Risks
Because the file is nearly empty, the main risk is user expectation: including it does not provide FLTK-specific logic beyond whatever surrounding code expects from `CheckIncludeFile`. If consumers assume additional compatibility behavior, they will not find it here.

## Test/Build Signals
The signal is simply whether subsequent `check_include_file()` calls are available and function normally after the include.
