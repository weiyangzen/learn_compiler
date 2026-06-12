# Research: sources/gcc/libgcc/config/visium/crtn.S

## Purpose
This file terminates the Visium `.init` and `.fini` sequences. It restores the frame established by `crti.S` and returns control to the caller.

## Important APIs/Data Structures
The file contributes the tail instructions for `.init` and `.fini`; it does not introduce new named functions beyond the section continuations. The implicit stack layout is the two-word frame containing saved `r22` and `r21`.

## Control Flow
Both section bodies load the previous frame pointer and return address from the stack, branch through `r21`, and pop the eight-byte frame in the delay slot. The `.init` and `.fini` tails are symmetrical so whichever section the linker is closing gets a valid return sequence.

## Dependencies
It depends on the exact frame shape laid down by `sources/gcc/libgcc/config/visium/crti.S` and on Visium branch-delay-slot semantics. The assembler must support the section-merging model used by crt objects.

## Integration Points
`crtn.S` is linked last among the `.init`/`.fini` crt fragments, so every intermediate constructor/destructor body is enclosed between the prologue from `crti.S` and the epilogue here. That pairing is the whole point of the file.

## Risks
This code assumes the prologue saved the right registers in the right order and that no intermediate code corrupts the frame convention. An incorrect branch target or stack pop here would break process startup/shutdown globally.

## Test/Build Signals
The strongest signal is that the file is intentionally tiny and mirrors `crti.S`. Successful linking and execution of constructors/destructors on Visium targets is the practical validation path.
