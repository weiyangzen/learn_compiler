# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m64-13.c

## Purpose
This file validates LP64 s390 handling of the boolean `backchain` target option with a baseline of `-mno-backchain`. It checks that function-specific attributes and pragmas can enable `backchain`, preserve `no-backchain`, and resolve repeated option strings using last-occurrence precedence.

## Important APIs/Data Structures
- `__attribute__ ((target ("backchain")))` and `__attribute__ ((target ("no-backchain")))`.
- `#pragma GCC target ("backchain")`, `#pragma GCC target ("no-backchain")`, and `#pragma GCC reset_options`.
- DejaGnu `scan-assembler` checks for markers `ba1` and `ba0`.
- Empty functions used solely to anchor backend option summaries.

## Control Flow
`fn_default_start` confirms the command-line default `ba0`. Attribute cases then toggle to `ba1`, keep `ba0`, and test both `no-backchain,backchain` and `backchain,no-backchain` orderings. The pragma section mirrors that sequence and resets to the translation-unit baseline between groups. The back half of the file also combines pragmas and attributes to verify consistent precedence when both mechanisms are stacked on a declaration.

## Dependencies
- GCC s390 LP64 backend support for backchain prologue options.
- DejaGnu assembly scanning and `target_attribute` capability detection.
- `-save-temps -mdebug` to preserve the `ba` markers in assembly.
- Stable backend annotation output.

## Integration Points
- Part of the s390 target-option matrix and specifically relevant to prologue/ABI-related option propagation.
- Exercises backend logic that builds function-local target flags from command-line defaults plus override layers.
- The same marker conventions are reused by nearby tests for other boolean options like `htm` and `hard-dfp`.

## Risks
- The test does not inspect actual prologue instructions, so it cannot prove the backchain code shape changed correctly.
- Annotation format changes can invalidate the test without a real semantic regression.
- Because all cases are handwritten and repetitive, maintenance mistakes are easy to introduce.
- LP64-only coverage leaves 31-bit `backchain` behavior to separate files.

## Test/Build Signals
- Build gate: LP64.
- Baseline flags include `-mno-backchain`.
- Passing output contains `ba0` on defaults/resets and `ba1` where `backchain` is explicitly enabled.
- Wrong `ba` markers imply incorrect override merging or scope reset behavior.
