# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-27.c

## Purpose
This test verifies per-function control of the S/390 `mvcle` option in a translation unit whose baseline uses `-mno-mvcle`. It checks attribute overrides, pragma overrides, last-setting precedence, mixed pragma-plus-attribute behavior, and restoration to the default `mv0` state after resets.

## Important APIs/data structures
- `__attribute__ ((target ("mvcle")))` and `__attribute__ ((target ("no-mvcle")))` are the key function-scoped APIs.
- `#pragma GCC target ("mvcle")`, `#pragma GCC target ("no-mvcle")`, and `#pragma GCC reset_options` test pragma scoping.
- Empty probe functions encode the tested state into assembly through `-mdebug`.
- `scan-assembler` matches on `mv0` and `mv1` are the primary signals; stable companion markers like `zv1` and `wd1` prove isolation from unrelated options.

## Control flow
The file is divided into start, attribute, pragma, mixed pragma-plus-attribute, and end sections. Cases with repeated settings prove last-option-wins semantics, while the mixed section shows that a function attribute can override the active pragma state for the specific function being declared.

## Dependencies
It depends on a non-`lp64` S/390 target, the `target_attribute` capability, and backend support for the baseline `-m31 -march=z13 -mtune=z10 -mno-mvcle -mvx -mhtm -mpacked-stack -mzvector -mzarch -mwarn-dynamicstack`.

## Integration points
The file integrates GCC's generic target attribute parser, pragma state stack, S/390 option merging, and backend debug-note emission. It is especially relevant to the code path that copies current target options into per-function metadata at declaration time.

## Risks
This is a metadata-level regression only; it does not validate that the backend actually emits or suppresses MVCLE-based code sequences appropriately. It is also brittle to any rename of the `mv0`/`mv1` tags or the `fn:` debug-note format.

## Test/build signals
The build signal is successful assembly under the specified baseline flags. The test signal is the full set of `scan-assembler` matches proving `mv0` or `mv1` at the right probe functions, plus correct restoration at `fn_default_end`.
