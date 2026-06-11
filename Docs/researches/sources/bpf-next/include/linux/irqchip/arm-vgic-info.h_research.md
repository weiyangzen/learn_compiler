# Research: sources/bpf-next/include/linux/irqchip/arm-vgic-info.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-vgic-info.h`
Purpose: shared structure for exposing host GIC capabilities and MMIO resources to KVM VGIC code. Important symbols: `enum gic_type`, `struct gic_kvm_info`, and `vgic_set_kvm_info()` behind `CONFIG_KVM`. Dependencies: resource and I/O types plus KVM config. Risks/study notes: the struct captures capability bits like `has_v4`, `has_v4_1`, and `no_hw_deactivation`, so it is a compact interface boundary between irqchip initialization and virtualization code.
