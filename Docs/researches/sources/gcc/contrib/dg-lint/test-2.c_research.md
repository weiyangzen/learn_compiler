# Research: sources/gcc/contrib/dg-lint/test-2.c

## Purpose
`test-2.c` is another negative fixture for `dg-lint`, focused specifically on invalid directive ordering between `dg-require-effective-target` and `dg-do`.

## Important APIs/Data Structures
The payload is a two-line comment sequence containing a `dg-require-effective-target` directive followed by `dg-do compile`. This mirrors the ordering rule enforced in `dg-lint`'s `on_directive()` logic.

## Control Flow
The file has no runtime behavior. A linter pass should encounter the first directive, record it in `FileState`, then flag the later `dg-do` as appearing after a `dg-require*` directive.

## Dependencies
Its consumer is `sources/gcc/contrib/dg-lint/dg-lint`, and the emitted diagnostics depend on `libgdiagnostics.py` plus the underlying shared library. The source itself has no standalone dependencies.

## Integration Points
This fixture documents and exercises a specific testsuite policy drawn from GCC internals documentation and linked in the comment header. It is useful for spot-checking grouped warning-plus-note diagnostics.

## Risks
As with `test-1.c`, the lack of an executable assertion harness means it is only a manual regression aid unless external test runners capture and compare linter output. The fixture covers a single policy and therefore offers narrow behavioral coverage.

## Test/Build Signals
Its presence is a test signal for `dg-lint` ordering diagnostics. There are no meaningful compiler build signals associated with the file.
