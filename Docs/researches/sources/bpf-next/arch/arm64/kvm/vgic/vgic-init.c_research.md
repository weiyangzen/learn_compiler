# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-init.c

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-init.c`
Lifecycle and platform bring-up code for in-kernel VGIC instances across GICv2/v3/v5.

- Purpose: create, initialize, reset, map, and destroy VGIC state; wire per-vCPU private IRQs; finalize GIC-related ID registers; initialize host-side VGIC hardware support and maintenance IRQs.
- Important symbols/configuration: `kvm_vgic_create()`, `vgic_init()`, `vgic_lazy_init()`, `kvm_vgic_map_resources()`, `kvm_vgic_finalize_idregs()`, `kvm_vgic_hyp_init()`, `kvm_vgic_init_cpu_hardware()`, plus private IRQ allocation helpers and VCPU init/reset/destroy paths.
- Dependencies: VM/vCPU locking (`kvm->lock`, `config_lock`, `slots_lock`, per-vCPU mutexes), model-specific backends (`vgic_v2_*`, `vgic_v3_*`, `vgic_v4_*`, `vgic_v5_*`), timer reinit for GICv5, irq routing setup, and KVM ID-reg helpers.
- Integration role: this is the orchestration layer connecting generic KVM VM lifecycle to the chosen virtual GIC model and its MMIO/sysreg resources.
- Risks: concurrency is the main complexity; creation explicitly synchronizes against vCPU creation and ioctls to avoid inconsistent per-vCPU IRQ arrays. ID register fixups are ABI-sensitive and depend on whether an in-kernel irqchip exists. Cleanup paths have to distinguish failed vCPU creation from normal teardown.
- Study notes: read the comment blocks; they explain the intended staging model clearly. The interaction between `kvm_vgic_create()`, `vgic_init()`, and `kvm_vgic_map_resources()` is the key lifecycle sequence.
