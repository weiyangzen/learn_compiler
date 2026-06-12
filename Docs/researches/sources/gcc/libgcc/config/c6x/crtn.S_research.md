# Research: sources/gcc/libgcc/config/c6x/crtn.S

## Purpose
This file provides the C6X-specific epilogue fragments for `.init` and `.fini`. It closes the section functions opened by `crti.S` by restoring `B3`, deallocating the stack frame, and returning.

## Important APIs/Data Structures
- `.init` epilogue sequence:
  - `ldw .d2t2 *+B15(4), B3`
  - `add .d2 B15, 8, B15`
  - `ret .s2 B3`
- `.fini` uses the same sequence.

## Control Flow
For each section, the file loads the saved return register from the stack, frees the eight-byte frame, executes the required `nop` delay slots, and returns through `B3`. It is purely the closing half of the section functions.

## Dependencies
- Must stay aligned with the frame layout emitted by `crti.S`.
- Depends on C6X return-delay semantics, hence the explicit `nop` padding after `ret`.

## Integration Points
- Linked after all other `.init`/`.fini` content to terminate the startup and shutdown functions.
- Uses the same `B15` frame layout and saved `B3` slot established in `crti.S`.

## Risks
- Delay-slot handling is architecture-specific; edits that change instruction count around `ret` can break execution sequencing.
- Frame-size mismatches with `crti.S` would restore the wrong value or corrupt the stack.

## Test/Build Signals
- Presence of matching `.init` and `.fini` epilogues is the main CRT-build signal.
- The explicit `nop` sequences show this file is hand-tuned to C6X return semantics rather than compiler-generated boilerplate.
