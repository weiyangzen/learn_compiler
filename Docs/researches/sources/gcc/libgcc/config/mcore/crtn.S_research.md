# Research: sources/gcc/libgcc/config/mcore/crtn.S

## Purpose
This file closes the MCore `.init` and `.fini` section wrappers established by `crti.S`, restoring `r15`, popping the 16-byte frame, and jumping back.

## Important APIs/Data Structures
- The `.init` fragment loads `r15` from `(r0, 12)`, adds 16 back to `r0`, and `jmp`s through `r15`.
- The `.fini` fragment mirrors the same epilogue.

## Control Flow
- After all linked `.init` or `.fini` contributions finish, execution falls into these epilogues.
- Each epilogue restores the exact state saved by `crti.S` and transfers control to the original caller.

## Dependencies
- The code depends on `crti.S` frame layout and on MCore using `r15` as the return-address register in this context.
- As with other crt epilogue fragments, correct linker placement is a functional dependency.

## Integration Points
- This file is the terminating half of MCore constructor/destructor section support.
- It ensures `.init` and `.fini` behave like proper functions after other startup objects inject work into those sections.

## Risks
- A one-word frame-layout mismatch would corrupt the startup return path for every binary on the target.
- Because the file only provides the epilogue, startup failures often appear distant from the actual cause.

## Test/Build Signals
- The main test signal is successful execution and return from global initializer/finalizer sequences on MCore.
- Successful standard crt linkage is also a strong structural signal for this file.
