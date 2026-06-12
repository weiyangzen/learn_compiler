# Research: sources/gcc/libgcc/config/c6x/crti.S

## Purpose
This file provides the C6X-specific `.init` and `.fini` prologue fragments that are linked before `crtbegin.o`. It establishes a minimal stack frame and saves the return register `B3` for startup and shutdown section execution.

## Important APIs/Data Structures
- Exported symbols: `_init`, `_fini`.
- Prologue instruction sequence:
  - `add .l2 -8, B15, B15`
  - `stw .d2t2 B3,*+B15(4)`

## Control Flow
The file contains two short section entries, one for `.init` and one for `.fini`. Each subtracts eight bytes from stack pointer `B15` and stores the return register `B3` at offset 4. There is no epilogue or return here; that is deferred to `crtn.S`.

## Dependencies
- Depends on C6X register/stack ABI and assembler syntax.
- Complements `crtn.S`, which restores `B3`, deallocates the frame, and returns.

## Integration Points
- Linked before `crtbegin.o` as the front half of `_init` and `_fini`.
- The prologue layout must match the restore sequence in `crtn.S` exactly.

## Risks
- Any disagreement with `crtn.S` over frame size or saved-register offset will break startup/shutdown control flow.
- The file assumes `B3` is the correct return register to preserve across section bodies.

## Test/Build Signals
- The exported `_init` and `_fini` symbols are the key output.
- The absence of return instructions signals the standard split-CRT design, with `crti` providing only entry framing.
