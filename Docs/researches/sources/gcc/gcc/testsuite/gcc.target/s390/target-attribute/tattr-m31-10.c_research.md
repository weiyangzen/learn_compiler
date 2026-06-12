# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-10.c

## Purpose
This test covers per-function control of `branch-cost` for `s390` in 31-bit mode. It ensures that `branch-cost=1` and `branch-cost=2` can be selected with attributes and pragmas, that repeated settings resolve in source order, and that changing `branch-cost` does not disturb unrelated backend options inherited from the file-level baseline.

## Important APIs/Data Structures
- `__attribute__((target ("branch-cost=...")))` is the direct API under test.
- `#pragma GCC target ("branch-cost=...")` and `#pragma GCC reset_options` provide scoped equivalents.
- `dg-options` sets the baseline to `-m31 -march=z10 -mtune=z13 -mbranch-cost=1` plus stack, float, vector, HTM, and execution flags.
- The only runtime-facing code elements are empty functions whose names encode which control path produced them: attribute-only, pragma-only, mixed pragma/attribute, and default boundaries.

## Control Flow
- `fn_default_start` records the baseline option set, with `bc1` as the expected branch cost marker.
- Attribute-only functions select `branch-cost=1`, `branch-cost=2`, and two duplicate-key combinations to verify last-wins behavior.
- Pragma-only blocks repeat the same cases lexically, with `reset_options` used after each scoped region.
- Mixed tests place a pragma around functions with their own target attribute, confirming that a function attribute can preserve or override the current pragma-provided branch cost.
- `fn_default_end` checks that all resets return the compiler to the original `bc1` baseline.

## Dependencies
- DejaGnu directives for assemble-only execution in non-`lp64` mode and for final assembly scanning.
- GCC `s390` backend support for `branch-cost` in target option strings and for `-mdebug` marker comments.
- No headers, helper macros, or external libraries participate.

## Integration Points
- Integrates with the option-merging layer shared by command-line switches, pragma stacks, and per-function attributes.
- Confirms that the branch-cost knob is orthogonal to architecture (`ar4`), tune (`tu7`), stack controls, floating-point mode, vector mode, HTM mode, and warning settings already present in the baseline.
- The test gives backend maintainers a localized regression signal if option propagation for numeric target arguments changes.

## Risks
- Numeric debug markers such as `bc1` and `bc2` are backend-internal observability hooks; if their formatting changes, the test may fail without a real semantic regression.
- Because the functions are empty, this does not check optimization heuristics that consume branch cost later in code generation.
- The test covers only two concrete branch-cost values and simple precedence cases.

## Test/Build Signals
- Baseline signals include `ar4`, `tu7`, `bc1`, `wf512`, `ba1`, `hf0`, `ht0`, `se1`, and `mv1`.
- `branch-cost=2` cases must change the debug marker to `bc2` while leaving the rest of the markers unchanged.
- Duplicate-setting cases encode precedence: `branch-cost=2,branch-cost=1` should end at `bc1`; the reversed order should end at `bc2`.
- The file is assemble-only under `dg-do assemble { target { ! lp64 } }` with `-save-temps -mdebug` enabled for inspection.
