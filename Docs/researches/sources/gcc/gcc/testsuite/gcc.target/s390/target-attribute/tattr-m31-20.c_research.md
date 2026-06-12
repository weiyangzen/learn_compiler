# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-20.c

## Purpose
This file is the opposite-baseline HTM test. It starts from `-mno-htm` and confirms that functions can opt into `htm`, opt back out, and combine pragma and attribute settings without leaking state outside the intended declaration or pragma region.

## Important APIs/Data Structures
- `__attribute__((target ("no-htm")))` and `("htm")` are the per-function option strings being exercised.
- `#pragma GCC target ("no-htm")`, `#pragma GCC target ("htm")`, and `#pragma GCC reset_options` provide scoped variants.
- `dg-options` defines a z10/z13 31-bit baseline with soft-float, no hard DFP, backchain enabled, no HTM, no VX, no zvector, small-exec enabled, and `mvcle` enabled.
- Debug assembly markers `ht0` and `ht1` are the primary state observations.

## Control Flow
- `fn_default_start` captures the baseline with `ht0`.
- Attribute-only cases toggle HTM and repeat the key in both orders to confirm rightmost precedence.
- Pragma-only sections mirror the same cases lexically with resets after each block.
- Mixed sections validate that a function attribute overrides a conflicting current pragma for the same `htm` key.
- `fn_default_end` confirms that the file-level no-HTM baseline is restored after all scoped changes complete.

## Dependencies
- DejaGnu assemble-only harness and post-build assembly scanning.
- GCC `s390` backend support for HTM target-string parsing and `-mdebug` marker comments.
- No local headers or runtime dependencies.

## Integration Points
- Complements `tattr-m31-19.c` by testing the same merge logic from the disabled baseline.
- Ensures HTM toggling is isolated from architecture, tune, warning threshold, backchain, float mode, and execution-model markers.
- Provides focused regression coverage for one backend capability flag inside the larger `target-attribute` suite.

## Risks
- Like the companion test, it is sensitive to debug marker naming and formatting.
- Empty functions do not verify actual transactional instruction selection.
- It does not test CPU support checks or pragma nesting beyond simple sequential scopes.

## Test/Build Signals
- Baseline functions should emit `ht0`, `ar4`, `tu7`, `ba1`, `hf0`, `se1`, and `mv1`.
- `htm` cases must change only the HTM marker to `ht1`.
- Duplicate-setting expectations are explicit: `htm,no-htm` ends at `ht0`, while `no-htm,htm` ends at `ht1`.
- The file uses `dg-do assemble { target { ! lp64 } }` and `-save-temps -mdebug`.
