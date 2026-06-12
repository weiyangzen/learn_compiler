# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-14.c

## Purpose
This file is the opposite-baseline `backchain` test. It starts from `-mbackchain` and confirms that function attributes and pragmas can selectively disable or re-enable backchain generation, while preserving the rest of the z10/z13 31-bit baseline and following the same precedence rules as the other target-attribute tests.

## Important APIs/Data Structures
- `__attribute__((target ("no-backchain")))` and `("backchain")` are the specific per-function controls.
- `#pragma GCC target` and `#pragma GCC reset_options` provide lexical scoping for the same options.
- `dg-options` defines baseline markers including `ar4`, `tu7`, `bc1`, `wf512`, `ba1`, `hf0`, `ht0`, and `mv1`.
- The source is structured as a fixed matrix of empty functions covering defaults, attributes, pragmas, mixed cases, and final restoration.

## Control Flow
- `fn_default_start` records the baseline, expecting `ba1`.
- Attribute-only tests switch to `no-backchain`, back to `backchain`, and then apply duplicate-key orderings to show that the last occurrence wins.
- Pragma-only tests repeat those cases with `reset_options` boundaries around each lexical region.
- Mixed sections verify that a function attribute still has authority over the same option even when a conflicting pragma is active.
- `fn_default_end` checks that the baseline `backchain` state is restored after all resets.

## Dependencies
- DejaGnu `dg-do assemble { target { ! lp64 } }`, `dg-require-effective-target target_attribute`, and `scan-assembler` support.
- GCC `s390` backend logic for per-function ABI option merging and `-mdebug` marker comments.
- No external includes or runtime components.

## Integration Points
- Complements `tattr-m31-13.c` by validating the same merge logic from the opposite initial state.
- Ensures that only the backchain marker changes while architecture, tune, stack, soft-float, HTM, vector, and execution-model markers remain stable.
- Provides coverage for the interaction between declaration attributes and pragma state in a backend ABI option.

## Risks
- The test is brittle with respect to debug marker naming (`ba0`/`ba1`).
- Because the functions are empty, it does not inspect real call frame setup or stack unwinding behavior.
- It does not test nested pragma scopes beyond simple sequential usage.

## Test/Build Signals
- Baseline functions must show `ba1` together with `ar4`, `tu7`, `wf512`, `hf0`, and `ht0`.
- `no-backchain` cases switch the option marker to `ba0`.
- Duplicate and mixed cases encode precedence: `backchain,no-backchain` ends at `ba0`, while `no-backchain,backchain` ends at `ba1`.
- The file is built only in non-`lp64` assemble mode with `-save-temps -mdebug`.
