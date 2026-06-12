# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-17.c

## Purpose
This test exercises `hard-float` versus `soft-float` as function-level `s390` target options in 31-bit mode, with a baseline of `-mhard-float`. It checks direct attribute overrides, pragma-scoped overrides, duplicate-key ordering, and the rule that a function attribute can override a conflicting enclosing pragma.

## Important APIs/Data Structures
- `__attribute__((target ("hard-float")))` and `("soft-float")` are the option strings under test.
- `#pragma GCC target ("hard-float")`, `#pragma GCC target ("soft-float")`, and `#pragma GCC reset_options` cover the scoped path.
- `dg-options` sets the baseline to z13/z10 with `-mno-hard-dfp -mhard-float -mno-vx -mhtm -mpacked-stack -mzvector`.
- Debug marker `hf1` means hard-float is active, while `hf0` means soft-float.

## Control Flow
- `fn_default_start` establishes the baseline state and should emit `hf1`.
- Attribute-only functions test hard-float, soft-float, and both duplicate-key orderings to demonstrate rightmost precedence.
- Pragma-only functions repeat those transitions lexically, with resets returning to the translation unit defaults after each region.
- Mixed cases wrap functions in a pragma and add per-function attributes, proving that the declaration attribute controls the effective float mode when both specify it.
- `fn_default_end` verifies that all scoped modifications have been fully unwound.

## Dependencies
- DejaGnu directives for assemble-only testing on non-`lp64` `s390`.
- GCC backend support for hard/soft float target strings and `-mdebug` assembly markers.
- No headers or external libraries are used.

## Integration Points
- Validates merge behavior for a floating-point ABI/codegen switch that can materially affect calling conventions and instruction use.
- Confirms that only `hf0/hf1` changes while markers for architecture, tune, hard DFP, HTM, packed stack, zvector, and dynamic stack warnings remain fixed.
- Fits the same precedence grid used throughout the `target-attribute` directory.

## Risks
- The test is observational only through debug markers and does not inspect emitted floating-point instructions.
- It may require maintenance if the backend changes how float mode is annotated under `-mdebug`.
- It does not test interaction with `-msoft-float` diagnostics or library-call lowering.

## Test/Build Signals
- Baseline markers include `hf1`, `ar7`, `tu4`, `hd0`, `ht1`, `ps1`, and `zv1`.
- `soft-float` cases must flip only the float marker to `hf0`.
- Order-sensitive cases expect `soft-float,hard-float` to end at `hf1`, while `hard-float,soft-float` ends at `hf0`.
- The build path is assemble-only with `-save-temps -mdebug` and a `! lp64` target guard.
