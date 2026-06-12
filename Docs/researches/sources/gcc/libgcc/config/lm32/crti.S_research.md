# Research: sources/gcc/libgcc/config/lm32/crti.S

## Purpose
This file provides the LM32 prologue fragments for the ELF `.init` and `.fini` sections, creating the stack frame shape that later startup objects extend.

## Important APIs/Data Structures
- It defines `_init` in `.init` and `_fini` in `.fini`.
- Both entry points save `ra` after decrementing `sp` by four bytes.

## Control Flow
- When `_init` runs, it allocates a small frame and stores the return address so later constructor code can execute inside a normal callable wrapper.
- The `.fini` half repeats the same prologue pattern for destructor/finalization code.

## Dependencies
- The file depends on linker ordering with `crtn.S`, which supplies the matching epilogues.
- It also depends on the target ABI choice that `ra` is the relevant saved return register.

## Integration Points
- These stubs are linked before crtbegin/crtend content so user and compiler-generated constructor/destructor fragments have a proper function envelope.
- They are part of the startup/runtime integration rather than general arithmetic support.

## Risks
- Any ABI change in stack layout or saved-register policy would require coordinated updates here and in `crtn.S`.
- Because the file is only a fragment, failures often show up as broken process startup or finalization rather than as isolated symbol errors.

## Test/Build Signals
- Signal comes from successful program startup/shutdown on LM32 and from correct execution of global constructors and destructors.
- Build-time linkage is also sensitive: missing pairing with `crtn.S` leaves unterminated `.init`/`.fini` sequences.
