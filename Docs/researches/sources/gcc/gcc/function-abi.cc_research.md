# Research: sources/gcc/gcc/function-abi.cc

## Purpose

This implementation file computes and queries GCC's model of function ABIs, with emphasis on which hard registers calls may fully or partially clobber. It provides initialization logic for predefined ABIs, region-level aggregation helpers, and routines that derive the ABI of calls from types, declarations, RTL call insns, or tree call expressions.

## Important APIs/Data Structures

- Global ABI storage:
  - `target_function_abi_info default_target_function_abi_info`
  - `this_target_function_abi_info` when `SWITCHABLE_TARGET` is enabled
- `predefined_function_abi::initialize(unsigned int, const_hard_reg_set)` populates:
  - `m_id`
  - `m_full_reg_clobbers`
  - `m_full_and_partial_reg_clobbers`
  - `m_mode_clobbers[NUM_MACHINE_MODES]`
- `predefined_function_abi::add_full_reg_clobber(unsigned int)` mutates initialized ABI state.
- `function_abi_aggregator::caller_save_regs(const function_abi&)` computes caller-save requirements across seen callees.
- Query helpers:
  - `call_clobbers_in_region`
  - `fntype_abi`
  - `fndecl_abi`
  - `insn_callee_abi`
  - `expr_callee_abi`
- Core supporting concepts come from `HARD_REG_SET`, `machine_mode`, `targetm.calls.*`, `targetm.hard_regno_mode_ok`, and `targetm.hard_regno_call_part_clobbered`.

## Control Flow

`predefined_function_abi::initialize` is the central algorithm:

1. Record the ABI ID and seed the full-clobber set.
2. Scan every machine mode and hard register to discover single-register partial clobbers and fold them into `m_full_and_partial_reg_clobbers`.
3. For each mode, start from the full-or-partial clobber set and remove registers that can safely hold that mode across a call, producing `m_mode_clobbers`.
4. Under `flag_checking`, revalidate the assumptions behind the single-register partial-clobber model with `gcc_assert`.

Other routines are selection logic:

- `caller_save_regs` iterates all ABI IDs, skips identical or unused cases, computes "extra clobbers" of each callee ABI relative to the caller ABI across all machine modes, intersects that with observed clobbers, and finally filters by `accessible_reg_set`.
- `call_clobbers_in_region` unions `mode_clobbers(mode)` for each ABI bit present in the `abis` bitmask and then intersects the result with the observed mask.
- `fntype_abi`, `fndecl_abi`, `insn_callee_abi`, and `expr_callee_abi` choose the best ABI source in descending specificity, with `-fipa-ra` and target hooks able to override the default path.

## Dependencies

- GCC backend and target interfaces from `backend.h`, `target.h`, `rtl.h`, `regs.h`, and `varasm.h`.
- Tree and callgraph support from `tree.h` and `cgraph.h`.
- Target hooks:
  - `targetm.calls.fntype_abi`
  - `targetm.calls.insn_callee_abi`
  - `targetm.hard_regno_mode_ok`
  - `targetm.hard_regno_call_part_clobbered`
- Interprocedural register-allocation state via `flag_ipa_ra`, `cgraph_node::rtl_info`, and `function_used_regs`.

## Integration Points

- Supplies ABI facts to register allocation and call-clobber reasoning in code-generation passes.
- Bridges frontend-visible function types and decls to backend register-preservation policy.
- Integrates with IPA register allocation by narrowing ABI masks for known local definitions.
- Supports both tree-based and RTL-based call analysis, so the same ABI model can be queried in multiple compiler stages.

## Risks

- The partial-clobber model assumes single-register evidence is enough to characterize multi-register behavior; unusual targets could violate that assumption and require a richer interface.
- `NUM_MACHINE_MODES` cross-products with all hard registers make initialization sensitive to target hook correctness and completeness.
- Region-level approximation in `call_clobbers_in_region` is conservative, not exact; misuse in precision-sensitive analyses could increase register pressure.
- The `-fipa-ra` specialization path depends on accurate callgraph RTL info; stale or missing metadata weakens the refinement and falls back to broader clobber assumptions.

## Test/Build Signals

- `flag_checking` assertions in `initialize` are an internal correctness signal for target hook consistency.
- This file is built into GCC backend infrastructure, so integration failures surface as compiler build errors or miscompilations in register-allocation/call-preservation logic.
- Nearby selftests in `function-tests.cc` cover function construction pipelines, but there is no direct unit test in this file for ABI-set computation.
