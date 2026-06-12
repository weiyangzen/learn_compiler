# Research: sources/gcc/libgcc/config/m68k/crtn.S

## Purpose
This file is the terminating half of the m68k `.init` and `.fini` wrappers, closing the frame established by `crti.S` and returning to the caller.

## Important APIs/Data Structures
- The `.init` fragment executes `unlk %fp` and `rts`.
- The `.fini` fragment mirrors the same epilogue.

## Control Flow
- Linked after all other `.init` content, the `.init` epilogue runs only after constructor-related code has finished.
- The `.fini` epilogue similarly terminates the finalization sequence.

## Dependencies
- It depends on `crti.S` having established a `%fp` frame with the same layout.
- Correct linker ordering is essential because the file is just an epilogue fragment, not a full routine on its own.

## Integration Points
- This object finalizes the m68k crt startup/destructor envelope used by the rest of GCC's runtime objects.
- Without it, `_init` and `_fini` would not return cleanly after running inserted constructor or destructor code.

## Risks
- A mismatch with the prologue in `crti.S` would corrupt the return path for all initialized binaries.
- Because the code is tiny, failures manifest as process startup or shutdown crashes rather than as local symbol errors.

## Test/Build Signals
- Validation comes from end-to-end constructor/destructor execution on m68k binaries.
- The object is also implicitly tested whenever the target's standard crt link sequence succeeds and returns correctly from `_init`/`_fini`.
