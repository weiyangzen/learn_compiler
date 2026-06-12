# Research: sources/gcc/gcc/m2/mc-boot/GmcPrintf.h

## Purpose
`GmcPrintf.h` declares mc-boot's public formatted-output API for stdout and arbitrary `FIO_File` handles.

## Important APIs/Data Structures
- `mcPrintf_printf0..4` write to `StdOut`.
- `mcPrintf_fprintf0..4` write to a caller-supplied `FIO_File`.
- All calls accept raw character arrays plus explicit lengths, matching the generated Modula-2-to-C calling convention.

## Control Flow
There is no implementation here. Callers select the overload based on argument count and route formatting work into `GmcPrintf.cc`.

## Dependencies
The header depends on `GSYSTEM.h` and `GFIO.h` in addition to the shared generated support scaffolding.

## Integration Points
This interface is used pervasively for status text, diagnostics, and generated comments. It also forms the basis for `GmcQuiet`, which conditionally forwards the same signatures.

## Risks
The contract exposes no variadic C interface, only fixed-arity wrappers. Callers must also know about the `%a` name-key convention from the implementation; it is not visible in the declaration comments.

## Test/Build Signals
The header uses the standard generated `EXTERN` pattern and should link directly against `GmcPrintf.cc`. Validation mainly comes from downstream formatting behavior rather than from this declaration file alone.
