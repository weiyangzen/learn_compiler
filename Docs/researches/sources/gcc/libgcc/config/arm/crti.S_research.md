# Research: sources/gcc/libgcc/config/arm/crti.S

## Purpose
Defines the prologue portion of the ARM `_init` and `_fini` section entry points. It creates the initial stack frame into which user and runtime initialization/finalization code is linked.

## Important APIs/Data Structures
Exports `_init` and `_fini`, defines the `FUNC_START` macro, and emits EABI alignment-preservation attributes when appropriate. The important implicit data structure is the stack frame layout produced by the prologue.

## Control Flow
There is minimal control flow: `_init` and `_fini` each expand `FUNC_START`, which either pushes a Thumb register set or builds a full ARM-mode stack frame with saved call-preserved registers and `lr/pc`. The file intentionally stops after the prologue so later linked objects can append body code in the same sections.

## Dependencies
Depends on build mode (`__thumb__` versus ARM state), ELF/EABI attributes, and the matching epilogue definitions in `crtn.S`. It is part of the classic `crti/crtn` startup object pair.

## Integration Points
This object is linked at the beginning of `.init` and `.fini` section composition for ARM targets. It frames whatever constructor/destructor or user-supplied section code the linker places between `crti.o` and `crtn.o`.

## Risks
The prologue must stay exactly paired with `crtn.S`; changing one without the other breaks return behavior and stack integrity. ARM versus Thumb frame differences also require consistent testing across instruction sets.

## Test/Build Signals
Successful linking of startup objects and correct execution of `_init`/`_fini` code are the main signals. Validation should ensure stack alignment and preserved-register behavior match EABI expectations in both ARM and Thumb modes.
