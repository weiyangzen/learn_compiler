# Research: sources/gcc/gcc/d/dmd/hdrgen.h

## Purpose
Declares the header-generation and pretty-printing entry points used to render D modules, statements, expressions, initializers, and types back into textual form for `.di` output, C++ header output, and AST/debug printing.

## Important APIs/data structures
`dmd::genhdrfile` emits a D header for one `Module`. `genCppHdrFiles` batches C++ header generation across `Modules`. `moduleToBuffer` serializes a module into an `OutBuffer`, optionally in VCG AST form. The overloaded `toChars` helpers and `parametersTypeToChars` expose a consistent formatting surface for AST nodes and parameter lists.

## Control flow
The header itself is declaration-only. Expected flow is: a caller prepares a `Module` or `Modules`, chooses an output mode, then appends formatted text into an `OutBuffer`. The helper `toChars` functions are the leaf conversion points that upstream pretty-printers rely on when emitting nested syntax.

## Dependencies
Depends on `globals.h` for `OutBuffer` and shared compiler types, and `mtype.h` for `ParameterList` and `Type`.

## Integration points
Ties parsing/semantic data structures to user-facing artifacts such as `.di` files and generated C++ headers. It also serves debug and tooling paths that need printable AST fragments without depending on the full semantic/codegen pipeline.

## Risks
Because this is a stringification boundary, stale declarations or incomplete overload coverage can silently produce malformed or misleading emitted headers. The public API is small, so any signature drift in `Module`, `Statement`, `Initializer`, or `Type` formatting fans out quickly.

## Test/build signals
Compilation requires `OutBuffer`, `Module`, and `ParameterList` to stay stable. Functional signals would be successful `.di`/C++ header emission and readable `toChars` output for AST diagnostics and debug dumps.
