# Research: sources/gcc/gcc/m2/pge-boot/main.cc

## Purpose
Defines the bootstrap executable entry point for the Modula-2 pge-boot environment. Its job is to hard-code module initialization and finalization order instead of relying on dynamic registration.

## Important APIs/data structures
- Large list of `extern "C"` declarations for `_M2_<module>_init` and `_M2_<module>_fini`.
- `main(int argc, char *argv[], char *envp[])`: invokes all registered modules.

## Control flow
- `main` performs a strictly ordered initialization sweep through runtime, diagnostics, storage, I/O, parser support, and finally `_M2_pge_init`.
- It then immediately calls `_M2_pge_fini` and unwinds all other `_fini` functions in exact reverse order.
- Returns `0` after the full init/fini cascade.

## Dependencies
- Depends entirely on the set of `_M2_*` symbols being provided by other bootstrap runtime objects.
- Declares but does not use `_exit`.

## Integration points
- This file is the concrete realization of the scaffold mentioned in `m2rts.h`.
- The function-order contract must match the generated startup code style also produced by `mklink.c` for similar bootstrap scenarios.

## Risks
- Ordering is manually encoded; adding, removing, or reordering modules requires careful maintenance.
- There is no error handling or early-exit path if any init routine fails or aborts.
- Because fini calls happen unconditionally after `_M2_pge_init`, this `main` assumes normal control returns from the program body.

## Test/build signals
- Successful link is a strong signal because every declared `_M2_*` symbol must resolve.
- Runtime signal is whether the bootstrap executable initializes the runtime and tears it down cleanly in the expected order.
