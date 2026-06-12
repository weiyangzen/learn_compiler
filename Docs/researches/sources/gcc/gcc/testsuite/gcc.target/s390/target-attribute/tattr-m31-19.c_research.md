# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-19.c

## Purpose
This file validates per-function enablement and disablement of hardware transactional memory through `htm` and `no-htm`, starting from a baseline where HTM is enabled. It checks the same precedence matrix as the neighboring tests: attribute-only overrides, pragma-only overrides, repeated keys with rightmost precedence, and attribute-over-pragma conflict handling.

## Important APIs/Data Structures
- `__attribute__((target ("htm")))` and `("no-htm")` are the direct per-function interfaces under test.
- `#pragma GCC target ("htm")`, `#pragma GCC target ("no-htm")`, and `#pragma GCC reset_options` provide the scoped path.
- `dg-options` uses a z13/z10 baseline with `-mhtm`, hard DFP, hard float, VX, packed stack, zvector, and no backchain.
- Debug markers use `ht1` and `ht0` to express the effective HTM state in assembly.

## Control Flow
- `fn_default_start` establishes the baseline and should emit `ht1`.
- Attribute-only tests toggle HTM on and off and repeat keys in both orders to validate last-wins semantics.
- Pragma-only sections reproduce the same scenarios with `reset_options` delimiting each scope.
- Mixed tests place conflicting attributes inside pragma scopes to prove that the per-function attribute supplies the final state for that function.
- `fn_default_end` checks that after all resets the file-level HTM-enabled baseline is restored.

## Dependencies
- DejaGnu assemble-only infrastructure for non-`lp64` targets.
- GCC `s390` backend support for HTM-related target strings and `-mdebug` markers.
- No headers or auxiliary code participate.

## Integration Points
- Exercises a capability flag that can affect instruction availability and runtime semantics, but does so strictly at the option-propagation layer.
- Confirms that only `ht1/ht0` changes; architecture, tune, DFP, float mode, VX, packed stack, and zvector markers stay fixed.
- Extends the target-attribute regression grid to transactional-memory support.

## Risks
- Marker-based verification can become stale if debug annotation conventions change.
- Empty functions do not prove the backend actually emits or suppresses transactional instructions.
- The test does not cover unsupported-CPU diagnostics or interactions with optimization passes.

## Test/Build Signals
- Baseline functions should show `ht1`, `ar7`, `tu4`, `hd1`, `hf1`, `vx1`, `ps1`, and `zv1`.
- `no-htm` cases must switch only the HTM marker to `ht0`.
- Order-sensitive cases expect `no-htm,htm` to end at `ht1`, while `htm,no-htm` must end at `ht0`.
- The file is assembled in non-`lp64` mode with `-save-temps -mdebug`.
