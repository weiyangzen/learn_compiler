# Research: sources/bpf-next/arch/arm64/kvm/hyp/vhe/sysreg-sr.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vhe/sysreg-sr.c`
- Purpose: VHE system-register save/restore logic for host, guest EL1, and nested guest EL2-visible state.
- Important symbols: `__sysreg_save_vel2_state()` / `__sysreg_restore_vel2_state()` move virtual EL2 state through EL1-compatible register views; `sysreg_save_*_vhe()` and `sysreg_restore_*_vhe()` wrap common state save/restore; `__vcpu_load_switch_sysregs()` / `__vcpu_put_switch_sysregs()` implement load/put-time sysreg switching.
- Nested EL2 handling: when `is_hyp_ctxt(vcpu)` is true, the code saves/restores guest EL2 state using EL1 accesses under VHE, including `SCTLR_EL2`, `TTBR*`, `TCR_EL2`, `TCR2_EL2`, `PIR*`, `POR`, `SP_EL2`, `ELR_EL2`, `SPSR_EL2`, and special `CNTHCTL_EL2` bit preservation.
- Dependencies: shared sysreg helpers from `hyp/sysreg-sr.h`, KVM context feature predicates (`ctxt_has_tcrx`, `ctxt_has_s1pie`, `ctxt_has_sctlr2`), nested virtualization helpers, and MPAM support.
- Integration role: used by the VHE world-switch path to keep the bulk of guest sysreg state off the hot EL2 trap path by loading once at `vcpu_load()` and saving once at `vcpu_put()`.
- Risks: EL1/EL2 register-view translation is subtle, especially in VHE versus non-VHE guest modes. `CNTHCTL_EL2`/`CNTKCTL_EL1` compatibility and feature-conditional save/restore are easy places for silent state skew.
- Study notes: separate “common/user state” from “virtual EL2 state”. The comments explicitly explain why some registers are handled on every guest entry/exit while others are only handled on load/put.
