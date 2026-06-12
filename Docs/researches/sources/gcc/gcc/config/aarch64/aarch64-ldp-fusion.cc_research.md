# Research: sources/gcc/gcc/config/aarch64/aarch64-ldp-fusion.cc

## Purpose
This file implements the AArch64 load/store pair fusion RTL pass. It detects compatible adjacent memory operations and rewrites them into `ldp`/`stp` pair forms, optionally with writeback, under target policy controls.

## Important APIs/data structures
- `struct aarch64_pair_fusion : public pair_fusion` specializes GCC’s generic pair-fusion framework for AArch64.
- Overridden hooks include `fpsimd_op_p`, `pair_mem_insn_p`, `pair_mem_ok_with_policy`, `pair_operand_mode_ok_p`, `gen_pair`, `pair_reg_operand_ok_p`, `pair_mem_alias_check_limit`, `should_handle_writeback`, `track_loads_p`, `track_stores_p`, `pair_mem_in_range_p`, `gen_promote_writeback_pair`, and `destructure_pair`.
- Helper routines `aarch64_destructure_load_pair`, `aarch64_destructure_store_pair`, and `aarch64_operand_mode_for_pair_mode` unpack or normalize pair patterns.
- `pass_ldp_fusion` is the pass wrapper; `make_pass_ldp_fusion` is the factory exposed to pass registration.

## Control flow
- The pass gate disables itself for non-optimized or debug-optimized builds and then selects early or late execution based on `reload_completed` and the `flag_aarch64_early_ldp_fusion` / `flag_aarch64_late_ldp_fusion` switches.
- During execution, it instantiates `aarch64_pair_fusion` and calls `run()`, delegating the traversal logic to the generic `pair_fusion` base class.
- Target-specific overrides classify candidate insns, reject unsupported modes such as pre-RA `TImode`, ensure memory offsets fit the `ldp/stp` immediate range, and generate fused or writeback-promoted patterns.
- Load/store tracking is controlled by tuning-policy enums in `aarch64_tune_params`.

## Dependencies
- Relies on GCC RTL and pass infrastructure: `rtl.h`, `rtl-iter.h`, `tree-pass.h`.
- Uses AArch64 helpers and attributes from `tm_p.h`, `insn-attr.h`, and backend hooks like `aarch64_gen_load_pair`, `aarch64_gen_store_pair`, `aarch64_mem_ok_with_ldpstp_policy_model`, and register predicate helpers.
- Depends on the generic `pair-fusion.h` framework.

## Integration points
- Registered twice in `aarch64-passes.def`, once before `pass_early_remat` and once before `pass_peephole2`, matching its early and late modes.
- Tightly coupled to `aarch64_tune_params.ldp_policy_model`, `stp_policy_model`, and `aarch64_ldp_alias_check_limit`.
- Uses instruction attributes (`get_attr_ldpstp`) and backend pattern constructors, so it sits directly on the machine-description boundary.

## Risks
- The profitability and legality decisions rely on policy helpers and mode checks; mistakes here would generate invalid addressing modes or miss register-allocation constraints.
- The canonical-mode helper for writeback promotion only handles specific pair modes and calls `gcc_unreachable` otherwise.
- Early fusion before RA is intentionally conservative for `TImode`; future mode additions need similar scrutiny.

## Test/build signals
- Exposes a standard `rtl_opt_pass` with a dedicated gate and factory, which is the usual GCC pass-integration pattern.
- Uses `gcc_checking_assert` heavily while destructuring pair patterns, signaling that correctness is expected to be validated in checking builds.
- Pass placement in `aarch64-passes.def` is a concrete build/integration signal that this optimization is part of the default AArch64 pipeline when enabled.
