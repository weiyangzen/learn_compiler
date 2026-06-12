# Research: sources/flex/tests/alloc_extra_r.l

## Purpose
This is the reentrant/prefixed variant of the extra-data allocation test. It checks the same core invariant as `alloc_extra_c99.l`, but through the reentrant API surface and generated names prefixed with `test`.

## Important APIs / Data Structures
The central structure is the same `struct Check`, passed through `%option extra-type="struct Check *"`. Important APIs are `testlex_init_extra`, `testget_extra`, `testset_in`, `testset_out`, `testalloc`, `testlex`, and `testlex_destroy`.

## Control Flow
`main` initializes the `Check` object, creates a `yyscan_t`, binds stdio, validates the extra object, and then scans stdin. Flex routes allocation through `testalloc` because of `%option noyyalloc`; that hook initializes `bar` on first use and revalidates all struct members before returning `malloc(size)`. The only lexical rule matches any byte or line break and calls `check_extra` on every token.

## Dependencies
The file depends on the reentrant flex runtime, `config.h`, and the generated prefixed API names. Like the C99 variant, it also relies on `strcmp` being available to `check_extra`.

## Integration Points
This scanner exercises the interaction between `%option reentrant`, `%option prefix="test"`, and `%option extra-type`. It should be run with `alloc_extra.txt` or equivalent multiline input to verify that the scanner survives nontrivial runtime usage after initialization.

## Risks
Coverage is narrow: the scanner does not transform input and does not test reallocation or multiple scanners in parallel. Any issue that only appears in non-prefixed or non-reentrant code paths will not be caught here.

## Test / Build Signals
Expected success signals are clean compilation, correct symbol prefixing, no assertion output from `check_extra`, and normal process exit. A failure typically indicates broken extra-data plumbing or incorrect custom allocator integration in reentrant mode.
