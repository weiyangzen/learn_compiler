# Research: sources/gcc/gcc/testsuite/jit.dg/test-alignment.c

## Purpose
This runtime C API testcase verifies that libgccjit can model explicit field alignment and preserve correct access semantics across multiple alignment sizes.

## Important APIs/Data Structures
- Native reference structs `s2`, `s4`, `s8`, `s16`, `s32`, `s64`, and `s128` with `aligned(N)` fields.
- Helper `create_aligned_code` builds reader and writer functions for each alignment using `gcc_jit_type_get_aligned`.
- Macro-generated verifiers fetch each writer function and confirm both stored field values and computed product.

## Control Flow
- `create_code` iterates through several alignments and emits paired functions per struct shape.
- Each writer sets `x = 5`, `y = 7`, then calls the corresponding reader to return `x * y`.
- `verify_code` invokes each generated writer on a native struct instance and validates return value plus field contents.

## Dependencies
- Depends on libgccjit alignment/type APIs and `harness.h`.
- Uses host C aligned structs as ABI references.

## Integration Points
- Tests type-system support for aligned fields rather than globals or variables.
- Provides broad coverage by spanning many alignment sizes in one testcase.

## Risks
- Large alignments can be target-sensitive or constrained by backend capabilities.
- Any mismatch between libgccjit’s constructed layout and the host compiler’s native aligned struct layout will surface as runtime failures.

## Test/Build Signals
- Runtime success requires correct symbol generation and layout across every alignment class.
- The repeated `35` result and stored `5`/`7` values form the concrete checks.
