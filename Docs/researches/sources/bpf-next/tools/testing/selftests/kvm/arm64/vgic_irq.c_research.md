# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_irq.c

Source group: `group-004623-27cca8a3cc19`
Grouped report: `Docs/researches/groups/group-004623-27cca8a3cc19_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/vgic_irq.c`
Purpose: exercises userspace IRQ injection paths into a vgic-backed guest across edge/level, EOI-split, preemption, active-state restore, and select two-vCPU corner cases. Important symbols: `test_args`, `kvm_inject_cmd`, injection descriptor tables (`inject_edge_fns`, `inject_level_fns`, `set_active_fns`), `guest_irq_generic_handler()`, `guest_inject()`, `test_inject_preemption()`, `guest_restore_active()`, and multi-vCPU scenarios `guest_code_asym_dir()`, `guest_code_group_en()`, `guest_code_timer_spi()`. Dependencies/integration: built on `gic.h`, `gic_v3.h`, `vgic.h`, KVM irq line/ioctl helpers, irqfd routing, MMIO register injection helpers, and guest exception handlers. Risks/study notes: invalid-intid behavior is interface-specific and sometimes silently ignored by the kernel; level-sensitive tests must explicitly deassert lines in-guest; preemption logic depends on priority programming and AP1R state.
