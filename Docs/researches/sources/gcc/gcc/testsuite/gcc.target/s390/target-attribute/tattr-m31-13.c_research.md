# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-13.c

## Purpose
This test verifies per-function toggling of the `backchain` option in 31-bit `s390` mode, starting from a baseline of `-mno-backchain`. It checks attribute-only overrides, pragma-only overrides, duplicate-key resolution order, and conflict resolution when a function attribute is declared inside an active pragma region.

## Important APIs/Data Structures
- `__attribute__((target ("backchain")))` and `("no-backchain")` are the per-function controls being exercised.
- `#pragma GCC target ("backchain")`, `#pragma GCC target ("no-backchain")`, and `#pragma GCC reset_options` are the scoped forms.
- `dg-options` supplies a z13/z10 baseline with hard DFP, hard float, VX, HTM, no packed stack, no small exec, and `-mno-backchain`.
- Assembly markers use `ba1` and `ba0` to record the effective backchain setting.

## Control Flow
- The file begins with `fn_default_start`, which should show baseline marker `ba0`.
- Attribute-only functions switch to `backchain`, switch back to `no-backchain`, and repeat both keys in opposite orders to establish last-wins semantics.
- Pragma-only blocks perform the same transitions lexically, each followed by `reset_options`.
- Mixed sections place a pragma around a function with its own attribute to confirm that the attribute chooses the final backchain state for that function.
- `fn_default_end` verifies that the file-level baseline remains intact after all scoped changes unwind.

## Dependencies
- DejaGnu assemble-mode infrastructure and `scan-assembler` postchecks.
- GCC backend support for backchain parsing in target strings and for emitting `-mdebug` option tags.
- No local project code or runtime support is referenced.

## Integration Points
- Probes the `s390` prologue/ABI option plumbing rather than code generation contents.
- Confirms that flipping `backchain` leaves markers for architecture, tune, stack options, hard DFP, float mode, vector mode, HTM, packed stack, and warning dynamic stack unchanged.
- Works as one focused regression test inside the broader target-attribute precedence suite.

## Risks
- `ba0`/`ba1` are implementation-facing observability markers; any backend formatting change can invalidate the test without changing user semantics.
- Empty functions do not demonstrate actual backchain instructions or prologue layout.
- The test only covers enable/disable behavior, not interactions with stack frame size or call ABI corner cases.

## Test/Build Signals
- Baseline functions should emit `ba0`, `ar7`, `tu4`, `hd1`, `hf1`, `vx1`, `ht1`, and `wd1`.
- `backchain` cases must flip only the backchain marker to `ba1`.
- Order-sensitive cases expect `no-backchain,backchain` to end at `ba1`, while `backchain,no-backchain` must end at `ba0`.
- The test runs as assemble-only for non-`lp64` targets with `-save-temps -mdebug`.
