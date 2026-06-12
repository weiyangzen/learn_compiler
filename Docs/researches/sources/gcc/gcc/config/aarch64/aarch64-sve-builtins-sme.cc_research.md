# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sme.cc

## Purpose
This file implements the runtime/compiler-side behavior of AArch64 SME intrinsics after shapes and definitions have identified a specific builtin form. It provides `function_base` subclasses for SME state queries, ZA/ZT0 loads and stores, ZA tile reads and writes, LUT operations, zero/undef operations, and the final `FUNCTION(...)` registrations that connect builtin names to implementation objects.

## Important APIs/Data Structures
- `load_store_za_zt0_base` and `read_write_za_base` are helper bases for ZA/ZT0 memory and tile operations. `read_write_za_base` picks an instruction code from `code_for_aarch64_sme(...)` based on ZA and tuple modes.
- Load/store helpers:
  - `has_in_range_vnum_arg` determines whether a `_vnum` form can use a specialized constant-offset encoding.
  - `add_load_store_slice_operand`, `add_load_store_operand`, `expand_ldr_str_za`, `expand_ldr_str_zt0`, and `expand_ld1_st1` build the final RTL operands for ZA/ZT0 memory instructions.
- State-query implementations:
  - `arm_has_sme_impl` folds to a constant when `TARGET_SME` is known, otherwise reads architectural state.
  - `arm_in_streaming_mode_impl` similarly folds for known streaming/non-streaming states or reads `SVCR`.
- Specialized intrinsic classes include `svcnts_bhwd_impl`, `svld1_za_impl`, `svldr_za_impl`, `svldr_zt_impl`, `svluti_lane_zt_impl`, `svluti_zt_impl`, `svread_za_slice_base`, `svst1_za_impl`, `svstr_za_impl`, `svsudot_za_impl`, `svundef_za_impl`, `svwrite_za_impl`, `svwrite_lane_zt_impl`, `svwrite_zt_impl`, `svzero_mask_za_impl`, `svzero_za_impl`, and `svzero_zt_impl`.
- `zero_slices_mode` maps SME group suffixes such as `vg1x2`, `vg2x4`, or `vg4x1` to the machine mode used for partial ZA zeroing.
- The trailing `FUNCTION(...)` block is the registration table that binds exported function names in `aarch64_sve::functions` to specific implementation classes and unspec/code parameters.

## Control Flow
Most intrinsics follow the `expand(function_expander &e)` path. The implementation inspects tuple/vector/group/mode metadata in `e`, chooses an instruction code or unspec, optionally rewrites arguments, and emits or selects the exact RTL pattern. A recurring branch is the `_vnum` fast path, where constant offsets use a dedicated encoding and non-constant or out-of-range offsets fall back to a generic address/slice form.

There is also a constant-folding path for a small subset of state-query intrinsics. `arm_has_sme_impl`, `arm_in_streaming_mode_impl`, and `svcnts_bhwd_impl` can return constant `gimple` results when target attributes make the answer known at compile time. Everything else primarily expands into exact machine instructions.

## Dependencies
- GCC IR and backend headers: `tree`, `gimple`, `rtl`, `recog.h`, `expr.h`, `emit-rtl.h`, `explow.h`.
- Shared SVE builtin framework: `aarch64-sve-builtins.h`, `aarch64-sve-builtins-base.h`, `aarch64-sve-builtins-functions.h`, and shape declarations from `aarch64-sve-builtins-shapes.h`.
- SME-specific declarations from `aarch64-sve-builtins-sme.h`.
- Generated or target-specific helpers such as `code_for_aarch64_sme`, `gen_aarch64_*`, `aarch64_sme_vq_immediate`, and register constants like `ZA_REGNUM`.

## Integration Points
- `aarch64-sve-builtins-sme.def` declares which intrinsic names exist and which shape/feature combinations they use; this `.cc` file provides the semantic backend for many of those names through the `FUNCTION(...)` table.
- `aarch64-sve-builtins-sme.h` exposes the registered `function_base` pointers referenced by the larger builtin registration framework.
- `aarch64-sve-builtins-shapes.cc` governs how arguments are formed and validated before control reaches these expanders.
- The implementations are tightly bound to target pattern generators in the AArch64 backend; instruction selection here assumes matching `insn_code` support exists.

## Risks
- ZA/ZT0 memory operations have nontrivial operand conventions. Misplacing slice, vnum, or memory operands would generate semantically wrong RTL while still compiling.
- Several operations silently ignore explicit `zt0` arguments and remove them from `e.args`; this is correct for the ACLE surface API but easy to break during refactors.
- The `_vnum` path depends on exact range logic derived from memory mode size. A wrong bound would either reject legal fast paths or emit illegal encodings.
- `svzero_za_impl` has two behaviors based on argument count, one for slice zeroing and one for whole-ZA zeroing. That split is compact but easy to misuse if shape-level signatures change.

## Test/Build Signals
- The file contains multiple compile-time folding hooks and direct `use_exact_insn` calls, so backend pattern availability is an immediate build signal.
- The dense `FUNCTION(...)` registration tail is a strong integration signal: missing implementations or mismatched constructor parameters would surface during compiler build or intrinsic expansion.
- There are no local tests in the file; validation depends on AArch64 SME ACLE tests covering state queries, ZA/ZT0 memory traffic, lane LUT intrinsics, and zero/read/write semantics in both streaming and streaming-compatible modes.
