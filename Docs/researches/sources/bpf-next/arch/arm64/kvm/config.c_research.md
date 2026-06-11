# Research: sources/bpf-next/arch/arm64/kvm/config.c

Source group: `group-000735-3087f17ddfb8`
Grouped report: `Docs/researches/groups/group-000735-3087f17ddfb8_research.md`

## `sources/bpf-next/arch/arm64/kvm/config.c`
- Purpose: declarative feature-policy engine for arm64 KVM system registers. It computes which bits are architecturally usable, forced `RES0/RES1`, or should trigger fine-grained traps based on guest-visible feature registers.
- Important symbols/config:
  - `struct reg_bits_to_feat_map` and `struct reg_feat_map_desc` describe per-register and per-bit feature dependencies.
  - The `NEEDS_FEAT*`, `FORCE_RES0`, `FORCE_RES1`, `DECLARE_FEAT_MAP*` macros build compact tables for `HCR_EL2`, `HCRX_EL2`, `SCTLR*`, `TCR2_EL2`, `MDCR_EL2`, `VTCR_EL2`, FGT registers, and GICv5 CPU-if FGT registers.
  - Predicate helpers like `feat_nv2()`, `feat_pauth()`, `feat_lpa2()`, `feat_pmuv3p*()` handle cases not expressible as a simple ID-field threshold.
  - `check_feature_map()` validates at init time that descriptors cover all non-RES bits.
  - `compute_fgu()` builds unsupported-feature trap masks per FGT group.
  - `get_reg_fixed_bits()` returns computed `res0/res1` masks for a specific sysreg.
  - `kvm_vcpu_load_fgt()` materializes final per-vCPU FGT register values, including nested overrides.
- Dependencies:
  - Relies on `kvm->arch.id_regs[]`, `kvm_has_feat*()` helpers, FGT mask tables from elsewhere, sysreg enums, and nested-vCPU state.
  - Some predicates consult host sysregs directly (`SMIDR_EL1`, `PMSIDR_EL1`, `TRBIDR_EL1`) and explicitly note that guest-view handling may need revisiting.
- Integration role:
  - Centralizes architectural feature gating so sysreg emulation and vCPU load paths do not need ad hoc per-bit policy.
  - Feeds both static RES0/RES1 behavior and dynamic FGT trap programming.
- Risks:
  - Macro/table style is compact but brittle: missing a bit mapping changes guest-visible ABI.
  - E2H-dependent semantics (`REQUIRES_E2H1`, `RES1_WHEN_E2H0`, `RES1_WHEN_E2H1`) add another axis of subtlety.
  - Predicate functions that currently look at host registers may diverge from a future guest-configurable model.
- Study notes:
  - Best reading order: descriptor macros, helper predicates, init-time validation, runtime `compute_resx_bits()`, then `kvm_vcpu_load_fgt()`.
  - `compute_resx_bits()` is the core algorithm; everything else is table data or a thin wrapper around it.
