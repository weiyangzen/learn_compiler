# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-16.c

## Purpose
This file is the opposite-baseline hard DFP test. Starting from `-mno-hard-dfp`, it validates that `hard-dfp` can be turned on per function through attributes or pragmas, turned back off again, and resolved correctly when the same key appears multiple times or conflicts between pragma scope and function declaration.

## Important APIs/Data Structures
- `__attribute__((target ("no-hard-dfp")))` and `("hard-dfp")` are the specific per-function APIs.
- `#pragma GCC target` and `#pragma GCC reset_options` exercise the pragma path.
- `dg-options` defines the baseline as `-m31 -march=z10 -mtune=z13 -mno-hard-dfp -mbackchain -mhard-float -mno-vx -mno-htm -mno-packed-stack -msmall-exec -mno-zvector -mmvcle -mzarch`.
- Debug markers use `hd0` and `hd1` as the primary observed state transitions.

## Control Flow
- `fn_default_start` captures the baseline marker set, including `hd0`.
- Attribute-only cases toggle the DFP state and verify last-wins behavior for duplicate keys in opposite orders.
- Pragma-only regions repeat the same cases lexically and call `reset_options` after each region.
- Mixed sections prove that when an attribute names `hard-dfp` or `no-hard-dfp`, it determines the final state for that function even inside a conflicting pragma region.
- `fn_default_end` confirms restoration to the baseline after all scopes unwind.

## Dependencies
- DejaGnu assemble/test directives and final assembly scanning.
- GCC `s390` backend support for DFP capability selection in target strings and debug comment emission.
- No runtime or project-local code dependencies.

## Integration Points
- Complements `tattr-m31-15.c` by exercising the same merge logic from the disabled baseline.
- Ensures DFP toggling is isolated from architecture, tune, stack controls, backchain, hard-float, HTM, small-exec, and `mvcle` settings.
- Forms part of the broader target-attribute regression grid that verifies each option independently.

## Risks
- The test is sensitive to backend marker naming conventions and may need updates if the debug output format changes.
- It does not inspect generated instructions or runtime floating-point semantics.
- There is no coverage for invalid combinations with soft-float or unsupported CPUs.

## Test/Build Signals
- Baseline functions should show `hd0`, `ar4`, `tu7`, `ba1`, `hf1`, `ht0`, `se1`, and `mv1`.
- `hard-dfp` cases must switch to `hd1` without changing the other markers.
- Ordering checks expect `hard-dfp,no-hard-dfp` to end at `hd0`, while `no-hard-dfp,hard-dfp` must end at `hd1`.
- The file is an assemble-only non-`lp64` testsuite case using `-save-temps -mdebug`.
