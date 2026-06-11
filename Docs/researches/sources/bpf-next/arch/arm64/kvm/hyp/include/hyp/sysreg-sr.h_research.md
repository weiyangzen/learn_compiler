# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/sysreg-sr.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/sysreg-sr.h`
- Purpose: sysreg save/restore helpers for host/guest CPU contexts, including feature-conditional state and AArch32 compatibility pieces.
- Important symbols/config:
  capability probes `ctxt_has_mte/s1pie/tcrx/s1poe/ras/sctlr2`;
  save/restore groups `__sysreg_save_common_state()`, `__sysreg_save_el1_state()`, `__sysreg_restore_el1_state()`, `__sysreg_restore_el2_return_state()`, `__sysreg32_save_state()`, `__sysreg32_restore_state()`;
  `ctxt_mdscr_el1()`, `ctxt_midr_el1()`, `to_hw_pstate()`.
- Dependencies/integration:
  used during world switch to snapshot/restore per-context architectural state, including feature-dependent registers and writable implementation ID regs.
- Risks:
  restoration ordering matters, especially around speculative-AT workaround and host vs guest context distinctions.
  `to_hw_pstate()` intentionally maps virtual EL2 return states onto hardware EL1 modes; nested behavior depends on that translation.
- Study notes:
  this header is the architectural state inventory for KVM arm64 contexts.
