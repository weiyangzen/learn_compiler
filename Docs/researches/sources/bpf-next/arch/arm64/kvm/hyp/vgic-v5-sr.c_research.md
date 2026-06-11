# Research: sources/bpf-next/arch/arm64/kvm/hyp/vgic-v5-sr.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/vgic-v5-sr.c`
- Purpose: VGICv5-specific save/restore helpers for APR, VMCR/ICSR, and private PPI state.
- Important symbols: `__vgic_v5_save_apr()`, `__vgic_v5_restore_vmcr_apr()`, `__vgic_v5_save_ppi_state()`, `__vgic_v5_restore_ppi_state()`, `__vgic_v5_save_state()`, `__vgic_v5_restore_state()`.
- Behavior: snapshots `SYS_ICH_APR_EL2`, `SYS_ICH_VMCR_EL2`, `SYS_ICC_ICSR_EL1`, architected/implementation-defined PPI active+pending bitmaps, enable bits, DVI routing, and per-PPI priority registers. Compat mode is explicitly disabled before restoring VMCR/APR via `SYS_ICH_VCTLR_EL2`.
- Dependencies/config: requires `linux/irqchip/arm-gic-v5.h`, assumes `VGIC_V5_NR_PRIVATE_IRQS` is a multiple of 64 and only supports 64 or 128 PPIs via `BUILD_BUG_ON`.
- Integration role: extends the VGIC world-switch path for GICv5 hardware with per-vCPU PPI virtualization state not present in the v3 file.
- Risks: hard-coded register fan-out for 64/128 PPIs means any architectural expansion must update this code; DVI ordering matters because restore selectively preserves pending state for non-DVI PPIs.
- Study notes: unlike `vgic-v3-sr.c`, this file is almost entirely structured register copy logic. The key concept is DVI-controlled ownership of PPIs between guest and host/hypervisor.
