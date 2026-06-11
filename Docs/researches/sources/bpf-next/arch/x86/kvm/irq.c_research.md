# Research: sources/bpf-next/arch/x86/kvm/irq.c

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/irq.c`
- Purpose: generic x86 KVM IRQ orchestration layer. It arbitrates pending interrupts/timers, bridges routing entries to PIC/IOAPIC/MSI/Hyper-V/Xen backends, maintains default routing, and integrates posted-interrupt bypass.
- Important symbols/configuration: `kvm_cpu_has_extint()` / `kvm_cpu_get_extint()` choose among PIC, Xen, split-irqchip userspace vectors; `kvm_set_msi()` and `kvm_msi_to_lapic_irq()` translate MSI routing into LAPIC delivery; `kvm_set_routing_entry()` installs backend-specific routing callbacks; `kvm_scan_ioapic_irq()` / `kvm_scan_ioapic_routes()` decide which EOIs need interception; `kvm_pi_update_irte()` manages posted-interrupt IRTE programming for irqfd bypass.
- Dependencies: depends on Hyper-V, IOAPIC, LAPIC, Xen, irqfd, and x86 backend hooks (`kvm_x86_call`). It is the hub that all interrupt-controller-specific files plug into.
- Integration role: central dispatcher between generic KVM APIs/ioctls and architecture-specific interrupt delivery machinery. It underpins `KVM_IRQ_LINE`, routing table setup, irqfd bypass, default IOAPIC/PIC routing, and migration of timer ownership.
- Risks: behavior differs substantially between full irqchip, split irqchip, and no irqchip modes. Some comments explicitly note correctness gaps around userspace LAPIC interrupt state and nested virtualization. Posted-interrupt bypass must carefully fall back when an IRQ is not single-destination/postable.
- Study notes: read this file as policy, not device emulation. The actual device models live elsewhere; `irq.c` decides which model gets used and when KVM can optimize delivery.
