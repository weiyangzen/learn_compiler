# Research: sources/gcc/libgcc/config/nvptx/crt0.c

## Purpose
This file is the NVPTX startup shim that sets up shared runtime state, runs global constructors, calls `main`, and communicates an exit status back to the host.

## Important APIs/Data Structures
Global state includes `int *__exitval_ptr`, shared arrays `__nvptx_stacks[32]` and `__nvptx_uni[32]`, a weak `__gbl_ctors()` hook, and the kernel entry `__main(int *rval_ptr, int argc, void **argv)`. A static aligned `stack[131072]` buffer provides a soft stack for lane 0.

## Control Flow
`__main` stores the host return-value pointer, preloads it with `255` as a failure sentinel, initializes the shared soft-stack and uniform-SIMT arrays, invokes `__gbl_ctors()`, and then calls `exit(main(argc, argv))`. The weak default `__gbl_ctors` body is empty and can be overridden by `gbl-ctors.c`.

## Dependencies
It depends on externally provided `exit` and user `main`, plus NVPTX-specific attributes such as `kernel`, `shared`, and `nocommon`.

## Integration Points
This is the device-side CRT entry for standalone or offload-generated NVPTX code. It also establishes the shared symbols expected by soft-stack and uniform-SIMT code paths.

## Risks
The fixed stack buffer and single-lane initialization imply strict assumptions about execution shape. If `exit` or host/device status handoff semantics change, failure reporting can break. Constructor behavior also depends on whether the weak default is replaced.

## Test/Build Signals
Signals include kernel entry generation, correct status propagation through `rval_ptr`, constructor execution before `main`, and working soft-stack operation for configurations that enable it.
