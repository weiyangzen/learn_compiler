# Research: sources/gcc/libgcc/strub.c

## Purpose
Implements the libgcc runtime support for stack scrubbing (`strub`). The functions in this file track the high-water mark of a scrubbed stack region and clear that region when leaving the protected scope.

## Important APIs/data structures
Exports `__strub_enter`, `__strub_update`, and `__strub_leave`. Important local interfaces are the attribute bundles `ATTRIBUTE_NOINLINE` and `ATTRIBUTE_STRUB_CALLABLE`, the stack-direction comparison macro `TOPS`, and target-policy macros such as `TARGET_STRUB_USE_DYNAMIC_ARRAY`, `TARGET_STRUB_MAY_USE_MEMSET`, and `TARGET_STRUB_DISABLE_RED_ZONE`.

## Control flow
`__strub_enter` records the caller frame address into a caller-supplied watermark pointer. `__strub_update` reads the current frame address and tightens the watermark if the stack moved farther in the growth direction. `__strub_leave` computes the `[base, end)` interval to scrub from the saved watermark and current stack address, optionally reroutes through a dynamic array to make a later `memset` transformation safe, optionally prevents red-zone use on targets that need it, and then clears the region word-by-word while using an empty asm memory operand to stop the compiler from deleting the stores.

## Dependencies
Depends on libgcc and target configuration headers such as `tconfig.h`, `tm.h`, `libgcc_tm.h`, and `libgcc2.h`, plus compiler builtins like `__builtin_frame_address` and `__builtin_stack_address`. The file also depends on target macros describing stack growth direction and red-zone behavior.

## Integration points
This is runtime support for GCC’s stack-scrubbing feature rather than a generic library utility. Front ends or middle-end passes that instrument functions for `strub` rely on these symbols to delimit, update, and clear the protected stack area.

## Risks
The code is security-sensitive and target-sensitive. Miscomputing the scrub interval can leave secrets on the stack or scribble on live frames. The comments already flag uncertainty about offsets on some platforms, and the red-zone/dynamic-array logic exists specifically because apparently simple optimizations such as turning the loop into `memset` can be unsafe.

## Test/build signals
The heavy use of target feature macros and optimization attributes is the main signal that this file is validated primarily through targeted code generation and runtime tests rather than by local assertions. Conditional use of `-fno-tree-loop-distribute-patterns` shows that optimizer interaction is a known correctness concern.
