# Research: sources/bpf-next/include/kvm/arm_vgic.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kvm/arm_vgic.h`
- Purpose: main type/macro declaration surface for ARM virtual GIC support across v2, v3, and v5.
- Important symbols/configuration: large set of interrupt classification/encoding macros (`irq_is_*`, GICv5 ID/type packing), core state types (`vgic_global`, `vgic_irq`, `vgic_dist`, `vgic_cpu`, `vgic_its`, redistributor/CPU-interface structs), and public operations for creation, injection, mapping, load/put, forwarding, and CPU hotplug.
- Dependencies/integration: ties together KVM core, IRQ domains, xarray, list/refcount/raw spinlocks, GICv4/v5 hardware structures, ITS integration, and per-VCPU redistributor state.
- Risks: many macros depend on exact `kvm->arch.vgic` layout and encoded INTID format; behavior branches heavily by `vgic_model`, especially for GICv5 PPIs/SPIs/LPIs; locking is fragmented (`irq_lock`, `ap_list_lock`, mutexes), so ownership rules matter.
- Study notes: this header is effectively the internal schema for VGIC state serialization and runtime routing; understanding `struct vgic_irq` and `struct vgic_dist` is the shortest path into the subsystem.
