# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-1.c

## Purpose
This LP64 s390 test verifies per-function overriding of the `arch` target setting between `z13` and `z10`. It ensures that command-line defaults (`-march=z13`) can be selectively replaced via `__attribute__((target))` and `#pragma GCC target`, and that repeated `arch` entries obey rightmost-wins semantics.

## Important APIs/Data Structures
- `__attribute__ ((target ("arch=z13")))` and `__attribute__ ((target ("arch=z10")))`.
- `#pragma GCC target ("arch=...")` plus `#pragma GCC reset_options`.
- DejaGnu controls:
  - `dg-do assemble { target { lp64 } }`
  - `dg-require-effective-target target_attribute`
  - `scan-assembler` checks for markers like `ar7` and `ar4`.
- Assembly metadata tags encode the selected architecture level per function.

## Control Flow
The file establishes a default LP64 baseline with `arch=z13`, confirmed by `fn_default_start`. Attribute tests then keep the baseline, downgrade to `z10`, and provide both `arch=z10,arch=z13` and `arch=z13,arch=z10` to prove ordering precedence. The pragma section mirrors that pattern and resets to the translation-unit defaults between override blocks. Mixed pragma/attribute cases later in the file verify which mechanism wins when both are present on the same declaration sequence.

## Dependencies
- GCC s390 LP64 backend with support for `arch=` target overrides.
- DejaGnu effective-target support for `lp64` and `target_attribute`.
- Saved assembly/debug output exposing the `ar` markers.
- Backend mapping from architecture names to emitted marker codes (`ar7`, `ar4`).

## Integration Points
- One member of the s390 target-attribute matrix, specifically covering architecture selection rather than boolean or numeric tuning knobs.
- Exercises code that materializes per-function backend option sets from the command line, pragma stack, and attributes.
- Its marker checks implicitly validate that architecture selection information survives far enough into code generation to appear in function-local assembly annotations.

## Risks
- The test assumes stable internal codes for architecture markers; renumbering or annotation refactoring would cause false failures.
- It does not inspect emitted instructions, so it cannot prove that `z10` vs `z13` instruction availability actually changed codegen.
- Mixed precedence scenarios are spread through repetitive boilerplate and are easy to overlook during manual review.
- The LP64-only gate means the same logic under 31-bit mode is covered elsewhere, not here.

## Test/Build Signals
- Build gate: `lp64` only.
- Baseline configuration: `-m64 -march=z13 -mtune=z10`.
- Pass criteria: default and reset functions show `ar7`; overridden functions show `ar4` or `ar7` according to the last specified `arch` value.
- Failures indicate incorrect option override ordering, reset behavior, or loss of per-function architecture metadata.
