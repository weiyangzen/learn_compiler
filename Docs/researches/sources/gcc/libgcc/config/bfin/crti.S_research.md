# Research: sources/gcc/libgcc/config/bfin/crti.S

## Purpose
This file provides the Blackfin-specific prologue fragments for the `.init` and `.fini` sections. It is meant to be linked before `crtbegin.o` so constructors, destructors, and exception-related startup/shutdown code have a correct function entry context on Blackfin.

## Important APIs/Data Structures
- Exported section entry symbols: `__init`, `__fini`.
- Conditional ABI handling:
  - `__ID_SHARED_LIB__`: save `P5` and later load `_current_shared_library_p5_offset_`.
  - `__BFIN_FDPIC__`: save `P3`.
- Common prologue instruction: `LINK 12`.

## Control Flow
There are two short entry-point bodies, one in `.init` and one in `.fini`. Each saves a register depending on the ABI mode, establishes a frame with `LINK 12`, and for shared-library mode adjusts `P5` by `_current_shared_library_p5_offset_`. There is no return sequence here; that is supplied later by `crtn.S`.

## Dependencies
- Depends on Blackfin assembler syntax and ABI macros `__ID_SHARED_LIB__` and `__BFIN_FDPIC__`.
- Shared-library path depends on `_current_shared_library_p5_offset_`, defined weakly in `crtlibid.S`.
- Complements `crtn.S`, which supplies the epilogues for the same sections.

## Integration Points
- Linked before `crtbegin.o` as the front half of `.init`/`.fini` section functions.
- Forms a three-file cluster with `crtlibid.S` and `crtn.S`.
- The frame setup and ABI register save policy must match the restoration sequence in `crtn.S`.

## Risks
- Any mismatch between the saved register here and the restored register in `crtn.S` will corrupt startup/shutdown flow.
- Shared-library and FDPIC modes diverge at assembly time, so partial testing may miss one ABI branch.
- The fixed `LINK 12` stack frame is part of the ABI contract for these stubs.

## Test/Build Signals
- `.ident "GNU C crti.o"` and the exported `__init`/`__fini` symbols are the key build artifacts.
- Conditional use of `_current_shared_library_p5_offset_` shows this file participates in both plain and shared-library startup builds.
- The absence of returns is itself a signal that this is only the prologue half of CRT section assembly.
