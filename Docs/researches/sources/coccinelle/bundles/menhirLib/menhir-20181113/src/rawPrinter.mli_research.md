# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/rawPrinter.mli

## Purpose
This interface exposes a minimal debugging printer for `IL` expressions that writes to an `out_channel`.

## Important APIs/Data Structures
- `Make` accepts a module providing `val f : out_channel`.
- The resulting module exports `val expr : IL.expr -> unit`.
- No tree representation is exposed; the debug format is intentionally private.

## Control Flow
- Interface-only file. Its contract is straightforward: instantiate once with an output channel, then call `expr` to dump an `IL.expr`.

## Dependencies
- Depends on `IL.expr` and standard output channels.
- Shields callers from the XML-like intermediate representation used internally.

## Integration Points
- Suitable for backend debugging tools or temporary instrumentation when inspecting generated `IL`.
- Because the surface is so small, it can be swapped in without affecting normal printer code paths.

## Risks
- The interface does not advertise any guarantees about output stability or completeness beyond being a debug dump.
- Lack of exposed configuration means behavior like omitted type information is fixed.

## Test/Build Signals
- Narrow API and debug-focused comments indicate non-production use.
- Compile-time type checking ensures only valid `IL.expr` values are passed in, but content validation lives entirely in the implementation.
