# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-2.c

## Purpose
This file is the z10-baseline counterpart to `tattr-m31-1.c`. It tests `arch` target selection in 31-bit mode when the translation unit starts with `-march=z10 -mtune=z13`, verifying that attributes and pragmas can move between `arch=z10` and `arch=z13`, that repeated keys use rightmost precedence, and that function attributes override conflicting active pragmas.

## Important APIs/Data Structures
- `__attribute__((target ("arch=z10")))` and `("arch=z13")` are the main per-function APIs.
- `#pragma GCC target ("arch=...")` and `#pragma GCC reset_options` provide lexical scope control.
- `dg-options` establishes the baseline as `-m31 -march=z10 -mtune=z13` plus stack, warning, backchain, float, HTM, and execution flags.
- The source follows the standard matrix layout: defaults, attribute-only cases, pragma-only cases, mixed precedence cases, and a trailing default restoration check.

## Control Flow
- `fn_default_start` captures the baseline state, which should include architecture marker `ar4`.
- Attribute-only cases set `arch=z10`, set `arch=z13`, and repeat the key in both orders to demonstrate last-wins semantics.
- Pragma-only sections reproduce those settings lexically and use `reset_options` to restore the command-line baseline between scopes.
- Mixed sections place attributes on declarations within a pragma region to show that the function attribute chooses the final architecture for that function.
- `fn_default_end` validates that all reset operations fully restore the original z10 baseline.

## Dependencies
- DejaGnu assemble-mode support for non-`lp64` targets and final assembly scanning.
- GCC `s390` support for per-function `arch` parsing and `-mdebug` marker emission.
- No includes or runtime code dependencies exist.

## Integration Points
- Complements `tattr-m31-1.c` to ensure architecture merge logic works symmetrically from both z10 and z13 baselines.
- Verifies that changing `arch` leaves tuning (`tu7`) and all other backend markers untouched.
- Provides regression coverage for command-line, pragma, and attribute interaction in the backend option stack.

## Risks
- The file relies on backend-internal debug markers `ar4` and `ar7`, making it sensitive to annotation format changes.
- Empty functions check option state only, not real instruction selection.
- The test does not validate diagnostics or unsupported architecture combinations.

## Test/Build Signals
- Baseline functions should emit `ar4`, `tu7`, `bc1`, `wf512`, `ba1`, `hf0`, `ht0`, and `mv1`.
- `arch=z13` cases must change only the architecture marker to `ar7`.
- Repeated-setting cases expect `arch=z13,arch=z10` to end at `ar4`, while `arch=z10,arch=z13` ends at `ar7`.
- The file is assembled only for non-`lp64` targets with `-save-temps -mdebug`.
