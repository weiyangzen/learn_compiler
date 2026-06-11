# Research: sources/bpf-next/arch/arm64/kvm/hyp/vgic-v3-sr.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vgic-v3-sr.c`
- Purpose: EL2-side save/restore and trapped system-register emulation for the VGICv3 CPU interface.
- Important symbols: `__gic_v3_get_lr()`/`__gic_v3_set_lr()` access list registers; `__vgic_v3_save_state()`/`restore_state()` manage LR/VMCR/HCR state; `__vgic_v3_activate_traps()`/`deactivate_traps()` program SRE and trap bits; `__vgic_v3_perform_cpuif_access()` dispatches trapped ICC_* sysregs.
- APR/LR handling: helpers for AP0R/AP1R banks and priority math (`__vgic_v3_bpr_min()`, `__vgic_v3_pri_to_pre()`, `__vgic_v3_get_highest_active_priority()`) implement virtual active/pending interrupt bookkeeping entirely in EL2.
- Trap emulation: reads/writes of `ICC_IAR*`, `EOIR*`, `DIR`, `BPR*`, `PMR`, `CTLR`, `IGRPEN*`, `APxR*`, `HPPIR*`, `RPR` are handled directly when not forwarded to nested virtualization.
- Nested virtualization: `__vgic_v3_check_trap_forwarding()` inspects guest-visible `ICH_HCR_EL2`, `HFGRTR_EL2`, `HFGWTR_EL2` to decide when sysreg traps must be forwarded instead of emulated locally.
- Dependencies: GICv3 sysreg encodings/macros, KVM vcpu ESR/sysreg helpers, static branches like `vgic_v3_cpuif_trap` and `vgic_v3_has_v2_compat`, and nested-context helpers.
- Integration role: this file is the in-hyp VGICv3 CPU-interface engine used during world switch and during trapped guest ICC sysreg accesses, minimizing host exits.
- Risks: many paths depend on subtle architectural rules around EOImode, BPR/priority grouping, SRE state, and nested forwarding. LR/APR state corruption would directly break interrupt injection/ack/EOI sequencing.
- Study notes: read in three layers: world-switch state save/restore, trap activation/deactivation, then trapped ICC sysreg emulation. The priority/APR code explains most of the file’s complexity.
