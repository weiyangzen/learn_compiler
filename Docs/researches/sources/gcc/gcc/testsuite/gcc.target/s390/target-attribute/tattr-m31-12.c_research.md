# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-12.c

## Purpose
This is the `warn-framesize` companion to `tattr-m31-11.c`, but built from the opposite baseline: `-march=z10 -mtune=z13 -mwarn-framesize=512`. It confirms that the compiler can move per function between `warn-framesize=512` and `warn-framesize=0`, while preserving all other baseline target options and honoring the same precedence rules for duplicated settings and pragma-plus-attribute combinations.

## Important APIs/Data Structures
- `__attribute__((target ("warn-framesize=0")))` and `("warn-framesize=512")` are the primary per-function interfaces.
- `#pragma GCC target ("warn-framesize=...")` and `#pragma GCC reset_options` implement lexical scope changes.
- `dg-options` establishes the opposite baseline from the z13/z10 test: `-m31 -march=z10 -mtune=z13 -mwarn-framesize=512`, with soft-float, no HTM, no VX, and other ESA-mode defaults.
- Function names are grouped so each cluster corresponds to one precedence scenario.

## Control Flow
- `fn_default_start` records the starting state, expecting `wf512`.
- Attribute-only functions flip between `0` and `512`, then repeat the option twice in different orders to prove that the rightmost entry wins.
- Pragma-only sections mirror those cases with explicit resets after each lexical block.
- Mixed tests combine an active pragma with a function attribute, showing that the declaration attribute overrides the enclosing pragma for the same key.
- `fn_default_end` validates restoration of the command-line baseline after all resets.

## Dependencies
- DejaGnu directives for non-`lp64` assemble testing and final assembly scanning.
- GCC `s390` support for warning-threshold options in target attributes/pragmas and `-mdebug` marker output.
- No headers or runtime dependencies appear.

## Integration Points
- Covers the same target option stack logic as `tattr-m31-11.c` but from the opposite initial state, which helps catch asymmetric merge bugs.
- Confirms stability of unrelated markers such as `ar4`, `tu7`, `bc1`, `hd0`, `ba1`, `hf0`, `ht0`, `se1`, and `mv1`.
- Fits into the larger `target-attribute` testsuite as one of many single-option precedence probes.

## Risks
- This file is still tied to backend comment markers (`wf0` and `wf512`) rather than observable executable behavior.
- Empty functions do not test whether warnings are emitted in practice for large stack frames.
- The test does not explore invalid numeric values or cross-option diagnostics.

## Test/Build Signals
- Baseline functions should emit `wf512` together with `ar4`, `tu7`, `bc1`, and the expected soft-float/no-HTM markers.
- Switching to `warn-framesize=0` must produce `wf0` only.
- Ordering expectations are explicit: `warn-framesize=512,warn-framesize=0` ends at `wf0`, while the reversed form ends at `wf512`.
- The build harness uses `dg-do assemble { target { ! lp64 } }` and `-save-temps -mdebug`.
