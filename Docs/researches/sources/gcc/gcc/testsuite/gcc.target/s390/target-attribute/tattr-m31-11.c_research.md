# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-11.c

## Purpose
This file tests per-function control of `warn-framesize` in a 31-bit `s390` configuration whose baseline already uses `warn-framesize=0`. The goal is to confirm that attributes and pragmas can switch between `warn-framesize=0` and `warn-framesize=512`, that repeated settings obey last-wins semantics, and that attribute-vs-pragma precedence behaves consistently.

## Important APIs/Data Structures
- `__attribute__((target ("warn-framesize=...")))` is the option-specific API under test.
- `#pragma GCC target ("warn-framesize=...")` scopes the same control until `#pragma GCC reset_options`.
- `dg-options` defines a rich baseline including `-m31 -march=z13 -mtune=z10 -mwarn-framesize=0 -mvx -mhtm -mpacked-stack -mzvector`.
- Assembly marker checks use `wf0` and `wf512` as the primary signals while also matching the unchanged surrounding option state.

## Control Flow
- The file starts from a baseline where `fn_default_start` should emit `wf0`.
- Attribute-only cases set `warn-framesize=512`, `warn-framesize=0`, and both duplicate-key orders to verify source-order resolution.
- Pragma-only blocks replicate those cases lexically and reset to defaults after each scope.
- Mixed pragma-plus-attribute functions prove that when both specify `warn-framesize`, the function attribute supplies the final value for that declaration.
- `fn_default_end` verifies recovery to the original command-line state after all resets.

## Dependencies
- DejaGnu assemble-mode execution with `target_attribute` support.
- GCC `s390` backend debug marker generation for frame-size warning thresholds.
- No runtime code, includes, or helper libraries are present.

## Integration Points
- Exercises GCC’s target option parser for numeric arguments embedded inside target strings.
- Confirms that changing the warning threshold does not disturb architecture (`ar7`), tune (`tu4`), stack size (`ss4096`), hard DFP (`hd1`), vector (`vx1`), HTM (`ht1`), packed stack (`ps1`), or zvector (`zv1`) settings.
- Serves as a regression guard around option stack handling for warning-like backend parameters.

## Risks
- The test depends on `-mdebug` assembly annotations rather than visible generated code; loss of marker stability would make it brittle.
- It validates option state recording, not whether later diagnostic machinery actually emits or suppresses frame-size warnings.
- Only two threshold values are covered.

## Test/Build Signals
- Baseline markers should include `wf0`, `ar7`, `tu4`, `vx1`, `ht1`, and `ps1`.
- `warn-framesize=512` cases must switch only the frame-size marker to `wf512`.
- Precedence cases expect `warn-framesize=0,warn-framesize=512` to end at `wf512`, and `warn-framesize=512,warn-framesize=0` to end at `wf0`.
- Build execution is assemble-only in non-`lp64` mode with `-save-temps -mdebug`.
