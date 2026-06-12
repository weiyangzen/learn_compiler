# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-9.c

## Purpose
This test checks that s390 31-bit compilation honors per-function overrides of the `branch-cost` target option through both the `target` attribute and `#pragma GCC target`. The file starts with `-mbranch-cost=2`, then verifies selective changes to `branch-cost=1`, restoration of the original value, and last-occurrence precedence when duplicate `branch-cost` entries are supplied.

## Important APIs/Data Structures
- `__attribute__ ((target ("branch-cost=...")))` for function-level option overrides.
- `#pragma GCC target ("branch-cost=...")` and `#pragma GCC reset_options` for scoped overrides.
- DejaGnu directives:
  - `dg-do assemble`
  - `dg-require-effective-target target_attribute`
  - `dg-final { scan-assembler "fn:... bc..." }`
- Backend option summaries encoded in assembly markers such as `bc2` and `bc1`.

## Control Flow
There is no executable control flow; the file is a declarative matrix of compiler states. `fn_default_start` records the baseline `bc2` setting. Attribute-based test functions then switch to `bc1`, retain `bc2`, and combine duplicated `branch-cost` arguments in both orders to confirm that the final entry wins. The pragma section repeats the same logic and uses `reset_options` to ensure the default `bc2` state is reinstated between pragma scopes. Later mixed pragma-plus-attribute declarations extend the precedence checks to combinations of both override mechanisms.

## Dependencies
- GCC s390 backend support for `branch-cost` and the `target` attribute.
- Non-LP64 effective target (`-m31`) and DejaGnu runner support.
- Assembly output containing stable debug markers.
- The common testsuite machinery that interprets `scan-assembler`.

## Integration Points
- Fits into the s390 target-attribute matrix where each file isolates one machine option and tests the same override semantics.
- Exercises option-merging code shared between command-line parsing, pragma state tracking, and function attribute application.
- Uses the same backend annotation format as neighboring tests, so it acts as a regression signal for both option propagation and annotation emission.

## Risks
- The test verifies compiler bookkeeping rather than branch-generation quality or optimization decisions affected by `branch-cost`.
- It is sensitive to any change in how backend debug markers are spelled or attached to functions.
- Dense repetition makes accidental copy-paste mistakes plausible during maintenance.
- Since all functions are empty, dead-code or optimization-path interactions are intentionally not covered.

## Test/Build Signals
- Gate: `dg-do assemble { target { ! lp64 } }`.
- Baseline options include `-m31` and `-mbranch-cost=2`.
- Expected pass condition: assembly shows `bc2` for default functions, `bc1` for overridden ones, and proper restoration after each `reset_options`.
- A regression is signaled by any missing `bc` marker or by wrong precedence when duplicated options are present.
