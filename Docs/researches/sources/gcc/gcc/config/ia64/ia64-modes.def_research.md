# Research: sources/gcc/gcc/config/ia64/ia64-modes.def

## Purpose
This machine-mode definition file tailors GCC's mode system to IA-64 ABI requirements, especially for extended floating-point formats whose size/alignment differ between ILP32, LP64, generic psABI, and HP-UX.

## Important APIs/Data Structures
- Mode-definition macros are the core API: `FRACTIONAL_FLOAT_MODE`, `FLOAT_MODE`, `ADJUST_FLOAT_FORMAT`, `ADJUST_BYTESIZE`, `ADJUST_ALIGNMENT`, `INT_MODE`, `CC_MODE`, `VECTOR_MODES`, and `VECTOR_MODE`.
- Key modes introduced here are `XF`, `RF`, `TF`, `OI`, `CCI`, and several small integer/float vector modes.
- The critical data dependencies are `TARGET_ILP32` and `TARGET_HPUX`.

## Control Flow
There is no runtime control flow, but the file encodes conditional mode properties through ternary expressions in the `ADJUST_*` macros. The logic first defines generic modes, documents the ABI mismatch, then patches size/alignment/format to the target-specific expectations.

## Dependencies
It depends on GCC's mode-generation machinery and on the target macros that indicate ILP32 versus LP64 and HP-UX versus non-HP-UX behavior. The comments make clear that the generic mode generator alone is insufficient for IA-64 ABI compatibility.

## Integration Points
The generated mode table feeds the entire compiler: frontends, RTL expansion, register allocation, calling convention code, and debugger/ABI interfaces all depend on these mode definitions being correct.

## Risks
Mode-definition mistakes are high impact because they create ABI breakage, wrong object layout, or invalid register/memory assumptions globally. The XF/RF adjustments are particularly fragile because they intentionally diverge from the naive 16-byte/16-byte defaults under specific target combinations.

## Test/Build Signals
Signals are mostly indirect: correct `sizeof`/alignment behavior for long-double-like types, correct calling conventions, and stable backend mode usage. This file is build-generated input rather than executable code, so regressions usually appear as broad ABI or codegen failures.
