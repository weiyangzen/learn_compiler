# Research: sources/gcc/gcc/gcc-main.cc

## Purpose
`gcc-main.cc` provides the standalone `main` entry point for the `gcc` driver binary while keeping the substantive driver implementation in `gcc.cc`, allowing the driver object code to be reused elsewhere such as `libgccjit.so`.

## Important APIs/data structures
- The key API is the `driver` class from `gcc.h`.
- `main` constructs `driver d(false, false)` where the constructor arguments control `can_finalize` and `debug`.

## Control flow
- Program startup enters `main(int argc, char **argv)`.
- `main` creates a `driver` instance with finalization and debug both disabled.
- It immediately dispatches to `d.main(argc, argv)` and returns that status code.

## Dependencies
- Core GCC driver dependencies pulled in through `config.h`, `system.h`, `coretypes.h`, `tm.h`, `xregex.h`, `obstack.h`, `intl.h`, `prefix.h`, `opt-suggestions.h`, and `gcc.h`.

## Integration points
- This file is the binary-facing bridge between the host process and the driver implementation in `gcc.cc`.
- The separation allows the driver code to be linked into `libgccjit.so` without this standalone `main`.

## Risks
- Behavior here is intentionally minimal, so the main risk is constructor contract drift: if `driver`’s initialization flags change meaning, this wrapper must be updated to preserve expected CLI behavior.
- Because it is a thin entry point, failures in driver startup are almost entirely delegated to `driver::main`.

## Test/build signals
- Successful linking of the `gcc` binary with a single exported `main` is the primary build signal.
- Runtime validation is simply that invoking `gcc` reaches the driver and returns its exit code unchanged.
