# Research: sources/gcc/gcc/config/aarch64/aarch64-narrow-gp-writes.cc

## Purpose
This file implements an RTL-SSA optimization pass that narrows eligible 64-bit general-purpose register writes to 32-bit writes when the upper 32 bits are proven zero, exploiting AArch64’s W-register zero-extension behavior.

## Important APIs/data structures
- `class narrow_gp_writes` owns the analysis and rewrite state.
- `m_nzero_map` records per-definition nonzero-bit masks; `m_curr_insn` supports a custom RTL hook.
- `lookup_mask_from_def`, `combine_mask_from_phi`, `optimize_single_set_insn`, `optimize_compare_arith_insn`, and `optimize_insn` are the core analysis/rewrite helpers.
- `reg_nonzero_bits_for_narrow_gp_writes` overrides `RTL_HOOKS_REG_NONZERO_REG_BITS` so generic `nonzero_bits()` becomes definition-sensitive.
- `pass_narrow_gp_writes` is the pass wrapper; `make_pass_narrow_gp_writes` is the pass factory.

## Control flow
- The pass constructor initializes dominance info, dataflow, RTL SSA, and installs the custom RTL hooks; the destructor restores global state and applies pending SSA updates.
- `execute()` walks EBBs in RPO, first summarizing GP-register phi masks conservatively across joins, then visiting nondebug insns and trying to narrow them.
- For plain `SET` insns, the pass computes nonzero bits of the source, records a narrower mask when available, and rewrites DImode results into a canonical `ZERO_EXTEND` of an SImode operation if safe.
- For flag-setting arithmetic `PARALLEL`s, it additionally checks condition-code mode constraints so narrowing does not change N/Z/V semantics.
- Rewrites are validated through RTL SSA change machinery (`rtl_ssa::recog`, `change_is_worthwhile`) before being committed.

## Dependencies
- Uses GCC RTL SSA, dataflow, dominance, and pass infrastructure: `df.h`, `rtl-ssa.h`, `tree-pass.h`, `rtl-iter.h`.
- Relies on instruction predicates/attributes from `insn-attr.h`.
- Uses global AArch64 options and tuning flags such as `aarch64_narrow_gp_writes` and `AARCH64_EXTRA_TUNE_NARROW_GP_WRITES`.

## Integration points
- Registered in `aarch64-passes.def` before `pass_free_cfg`, so it runs late while RTL SSA and CFG information are still available.
- Uses target tuning flags to decide whether the default mode should enable the pass.
- Interacts with later passes by preserving semantics through explicit `ZERO_EXTEND` wrapping instead of relying on implicit W-register behavior.

## Risks
- The pass temporarily overrides the global `rtl_hooks`, so any unintended interaction with concurrent analyses in the same phase would be sensitive.
- Correctness depends on subtle flag-mode reasoning, especially for `CC_Zmode`, `CC_NZmode`, and `CC_NZVmode`.
- Conservative fallback masks on backedges and untracked defs avoid unsoundness but can miss profitable cases.
- If later simplification removed the explicit `ZERO_EXTEND`, upper-bit clearing semantics could be lost; the pass explicitly documents this hazard.

## Test/build signals
- Rich `dump_file` tracing and `gcc_checking_assert` usage suggest this pass is intended to be debugged through RTL dumps and checking builds.
- Standard pass-data, gate, and factory wiring show it is production pipeline code rather than experimental dead code.
- The pass’s sensitivity to RTL recognition and profitability means codegen regression tests are the main validation mechanism.
