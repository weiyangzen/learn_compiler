# Research: sources/gcc/gcc/testsuite/gcc.target/s390/target-attribute/tattr-m31-21.c

## Purpose
This file validates per-function toggling of the `vx` vector facility in 31-bit `s390` mode, starting from a baseline where VX is enabled. It confirms that attributes and pragmas can select `vx` or `no-vx`, that repeated settings resolve by rightmost occurrence, and that a function attribute overrides a conflicting enclosing pragma.

## Important APIs/Data Structures
- `__attribute__((target ("vx")))` and `("no-vx")` are the direct per-function controls under test.
- `#pragma GCC target ("vx")`, `#pragma GCC target ("no-vx")`, and `#pragma GCC reset_options` provide lexical control of the same key.
- `dg-options` defines a z13/z10 baseline with hard DFP, hard float, VX enabled, HTM enabled, packed stack enabled, zvector enabled, and no small exec.
- Assembly marker `vx1` means the vector facility is enabled; `vx0` means it is disabled.

## Control Flow
- `fn_default_start` records the baseline with `vx1`.
- Attribute-only cases toggle VX in both directions and repeat duplicate keys to demonstrate last-wins semantics.
- Pragma-only sections reproduce the same transitions lexically, bounded by `reset_options`.
- Mixed pragma-plus-attribute cases confirm that the declaration attribute supplies the final VX state for the function when both mention the same option.
- `fn_default_end` validates restoration of the file-level baseline after all scope resets.

## Dependencies
- DejaGnu assemble-mode infrastructure for non-`lp64` targets and final assembly scans.
- GCC `s390` backend support for vector-facility target options and `-mdebug` marker emission.
- No runtime code, headers, or helper infrastructure are used.

## Integration Points
- Exercises target-option merging for a hardware capability that influences instruction availability and vector ABI details.
- Confirms that toggling VX leaves architecture, tune, DFP, float mode, HTM, packed stack, zvector, and dynamic-stack-warning markers unchanged.
- Extends the target-attribute suite’s consistent precedence matrix to the vector facility switch.

## Risks
- The test is tied to backend debug annotation names (`vx1`/`vx0`), which may change independently of semantics.
- Empty functions do not show actual vector instruction selection or register use.
- It does not cover invalid combinations with `zvector` or unsupported architecture levels.

## Test/Build Signals
- Baseline functions should emit `vx1`, `ar7`, `tu4`, `hd1`, `hf1`, `ht1`, `ps1`, and `zv1`.
- `no-vx` cases must flip only the VX marker to `vx0`.
- Precedence checks expect `no-vx,vx` to end at `vx1`, while `vx,no-vx` ends at `vx0`.
- The file is assembled with `-save-temps -mdebug` under a `! lp64` target guard.
