# Research: sources/gcc/libgcc/config/moxie/crti.S

## Purpose
This file opens the Moxie `.init` and `.fini` sections. It does not add a large startup routine; it simply provides the labels and function metadata needed for later linked fragments.

## Important APIs/Data Structures
The relevant exported symbols are _init, _fini, and the only sections involved are ".init", ".fini".

## Control Flow
There is effectively no executable work beyond section entry labels. The file exists so that user or compiler-emitted code placed in `.init` or `.fini` has a well-defined starting point.

## Dependencies
It depends on the linker concatenating `.init` and `.fini` sections in the expected crt order.

## Integration Points
It pairs with `crtn.S` to bracket the startup and finalization section contents for Moxie targets.

## Risks
Because the file is mostly metadata, the main risk is omission or link-order error rather than algorithmic bugs.

## Test/Build Signals
The main build signal is successful integration into the Moxie runtime startup objects. Runtime checks are lightweight: startup must enter and leave `.init` and `.fini` correctly, and soft-float code must match the compiler ABI.
