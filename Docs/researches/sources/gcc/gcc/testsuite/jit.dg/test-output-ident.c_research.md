# Research: sources/gcc/gcc/testsuite/jit.dg/test-output-ident.c
## Purpose
Checks that a translation-unit `#ident` string can be set through libgccjit and emitted into assembler output.

## Important APIs/Data Structures
The key API is `gcc_jit_context_set_output_ident`, which is used without constructing any functions or globals.

## Control Flow
`create_code` simply sets the output identifier to `"My comment"`. The harness compiles to assembler and dejagnu scans the textual output.

## Dependencies
Depends on `libgccjit.h` and `harness.h`, with compile-to-file mode enabled.

## Integration Points
This test targets translation-unit metadata emission rather than code generation or execution.

## Risks
Output-ident handling can be backend- or format-sensitive, so regressions may appear as dropped metadata or altered escaping in assembly.

## Test/Build Signals
The assembler file must be created and must contain an `.ident` directive with the configured string.
