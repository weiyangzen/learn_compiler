# Research: sources/bpf-next/arch/arm64/kvm/vgic/vgic-irqfd.c

Source group: `group-000740-bb3b0e9d93d9`
Grouped report: `Docs/researches/groups/group-000740-bb3b0e9d93d9_research.md`

## `sources/bpf-next/arch/arm64/kvm/vgic/vgic-irqfd.c`
IRQ routing and irqfd/MSI injection hooks for VGIC-backed KVM guests.

- Purpose: connect KVM generic IRQ routing entries to VGIC SPI or ITS MSI injection.
- Important symbols/configuration: `vgic_irqfd_set_irq()` injects routed SPIs; `kvm_set_routing_entry()` validates and installs routing callbacks; `kvm_set_msi()` and `kvm_arch_set_irq_inatomic()` handle MSI and atomic irqfd fast paths; `kvm_vgic_setup_default_irq_routing()` prebuilds default SPI routing.
- Dependencies: KVM IRQ routing core, VGIC injection APIs (`kvm_vgic_inject_irq`, `vgic_its_inject_msi`, `vgic_its_inject_cached_translation`), ITS availability checks, and `trace/events/kvm.h`.
- Integration role: gives userspace and irqfd a way to inject interrupts into the in-kernel virtual interrupt controller using standard KVM routing APIs.
- Risks: routing semantics differ for level vs edge/MSI paths; the atomic fast path intentionally only handles cases that are safe without sleeping. SPI numbering is offset by `VGIC_NR_PRIVATE_IRQS`, so routing bugs become guest-visible immediately.
- Study notes: concise file; best read alongside `kvm_vgic_setup_default_irq_routing()` in init code and the core injection functions it delegates to.
