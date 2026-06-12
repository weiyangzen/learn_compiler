# Research: sources/gcc/gcc/config/riscv/riscv-vector-builtins-shapes.cc

## Purpose
This file implements the RVV `function_shape` layer: it decides how builtin instances are enumerated, named, and validated from the declarative inventory. Where `riscv-vector-builtins-bases.cc` defines semantic lowering, this file defines API surface construction, including overloaded vs unique names, tuple/segment naming conventions, immediate-operand checks, and selective instance generation for supported type combinations.

## Important APIs and Data Structures
- `check_type`, `build_one`, `supports_vectype_p`, and `build_all` are the shared helpers that allocate argument lists, apply predication, filter unsupported types, and register overloaded/unique functions.
- `function_builder`, `function_group_info`, `function_instance`, and `function_checker` are the main framework abstractions used throughout.
- `SHAPE(DEF, VAR)` creates singleton `function_shape` objects and exports them through `namespace shapes`.
- `build_base` supplies the default `build` implementation by delegating to `build_all`.
- Major shape classes include:
  - `vsetvl_def`, `loadstore_def`, `indexed_loadstore_def`
  - `th_loadstore_width_def`, `th_indexed_loadstore_width_def`
  - `alu_def`, `alu_frm_def`, `widen_alu_def`, `widen_alu_frm_def`, `narrow_alu_def`, `narrow_alu_frm_def`
  - `no_mask_policy_def`, `return_mask_def`, `move_def`, `mask_alu_def`, `reduc_alu_def`, `reduc_alu_frm_def`
  - tuple/helper shapes such as `misc_def`, `vset_def`, `vget_def`, `vcreate_def`, `read_vl_def`, `fault_load_def`, `vlenb_def`
  - segment, crypto, and SiFive vendor shapes.
- Naming is assembled through builder helpers such as `append_base_name`, `append_name`, `append_sew`, and `append_nf`, plus shared suffix tables like `operand_suffixes`, `type_suffixes`, and `predication_suffixes`.

## Control Flow
- The file’s primary control flow is instance generation:
  1. a `function_group_info` arrives from the declarative inventory,
  2. the chosen shape’s `build` method iterates predication kinds and vector-type descriptors,
  3. `build_one` allocates argument types, applies predication, and registers overloaded and unique declarations.
- Specialized `build` overrides prune or reshape enumeration:
  - `indexed_loadstore_def` skips entries whose index type cannot be formed.
  - `supports_vectype_p` limits BF16 exposure to a small set of allowed shapes.
  - `build_th_loadstore` filters XThead width forms based on signedness and SEW constraints embedded in the base name.
  - `vcreate_def` derives argument count from outer and inner mode sizes instead of using ordinary operand allocation.
  - `read_vl_def` and `vlenb_def` synthesize singleton non-overloaded helpers directly.
- The secondary control flow is name generation. Each shape’s `get_name` decides the spelling of overloaded and unique forms, often with special rules for:
  - whether `_m` or `_rm` is suppressed for overloaded APIs,
  - whether SEW, NF, EI, or type suffixes appear,
  - whether tuple or reinterpret helpers encode both source and destination types.
- Several shapes also override `check` to enforce immediate ranges for VXRM, FRM, and tuple subvector indices.

## Dependencies
- Depends on `riscv-vector-builtins.h` for the core builder/checker framework, type metadata, suffix tables, predication enums, tuple helpers, and target/type constants.
- Includes GCC mode and target headers so naming/build logic can inspect `machine_mode`, mode sizes, tuple NF, and BF16 vector-type ranges.
- Depends on `riscv-vector-builtins-shapes.h` for exported declarations and on matching `function_base` behavior from the base registry, especially when overload eligibility is queried through `instance.base->can_be_overloaded_p(...)`.

## Integration Points
- This file is the naming and enumeration counterpart to `riscv-vector-builtins-functions.def`; each declarative entry selects one of these shapes.
- It integrates directly with `riscv-vector-builtins-bases.cc` by consulting base-policy methods during overloaded name generation and validation.
- The builder registrations produced here are what become the exposed GCC RVV intrinsic APIs, so any naming rule in this file has direct user-facing impact.
- Crypto, BF16, tuple, segment, and vendor-specific shapes demonstrate that the same mechanism scales across standard and extension-specific naming conventions.

## Risks
- API spelling rules are distributed across many `get_name` overrides, so naming consistency is a major maintenance risk.
- Overloaded vs unique handling is subtle; returning `nullptr` in the wrong case can silently drop overloads or expose unsupported ones.
- The BF16 `supports_vectype_p` filter is shape-based rather than operation-based, which is compact but easy to invalidate when new shapes are introduced.
- XThead width filtering uses substring tests on base names. That is pragmatic but brittle if naming conventions change.
- Immediate-range checks depend on positional arguments (`arg_num() - 2`, tuple index positions, etc.); operand-schema evolution can break them if not updated in lockstep.

## Test/Build Signals
- Correctness is signaled when generated intrinsic names match the RVV intrinsic specification and when only legal overload/type combinations are emitted.
- Build success depends on complete alignment between shape names exported here, shape declarations in the header, and declarative references in `functions.def`.
- This file contributes both compile-time API generation and semantic validation, so regressions can show up as missing builtins, wrong names, or bad immediate diagnostics.
- No tests or builds were run during this research task.
