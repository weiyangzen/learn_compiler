# Research: sources/gcc/libgcc/config/microblaze/crti.S

## Purpose
This file provides the MicroBlaze `.init` and `.fini` prologues and also initializes the hardware stack-protection registers from weak linker symbols during `_init`.

## Important APIs/Data Structures
- It defines `__init` in `.init` and `__fini` in `.fini`.
- Weak symbols `_stack` and `_stack_end` default to `0xffffffff` and `0` when the linker script does not override them.
- `__init` writes those bounds into special registers `rshr` and `rslr` via `mts`.

## Control Flow
- Both entry points start by reserving eight bytes on the stack and saving `r15`.
- During `__init`, the routine loads `_stack` and `_stack_end` and programs the stack high and low limit registers before any later init code runs.
- The `.fini` entry is only a prologue; `crtn.S` supplies the matching restore-and-return sequence.

## Dependencies
- The file depends on MicroBlaze special registers `rshr` and `rslr`, linker-provided or weak-default stack bound symbols, and `crtn.S` for epilogues.
- On Linux it also emits `.note.GNU-stack` metadata to keep the stack non-executable.

## Integration Points
- This is startup integration code, not a general-purpose library helper: it establishes both the `.init`/`.fini` wrapper and the process stack-limit hardware state.
- The weak symbols let board support packages or linker scripts opt into more precise stack bounds without changing the source.

## Risks
- If `_stack` and `_stack_end` are left at defaults, the stack-limit programming still succeeds syntactically but may provide little real protection.
- Any mismatch with `crtn.S` frame handling or with hardware expectations for `rshr`/`rslr` would affect all program startup on the target.

## Test/Build Signals
- Validation includes startup tests that inspect or rely on stack-limit registers and ordinary constructor/destructor execution on MicroBlaze.
- The `.note.GNU-stack` emission is also a useful build signal on Linux because it affects executable-stack metadata.
