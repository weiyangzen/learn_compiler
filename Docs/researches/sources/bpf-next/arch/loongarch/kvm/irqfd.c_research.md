# Research: sources/bpf-next/arch/loongarch/kvm/irqfd.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/irqfd.c`
- Connects generic KVM irq routing / irqfd infrastructure to LoongArch in-kernel interrupt controllers.
- `kvm_set_pic_irq()` maps IRQCHIP routes directly to `pch_pic_set_irq()`, while `kvm_set_msi()` forwards MSI routes through `pch_msi_set_irq()`.
- `kvm_set_routing_entry()` populates per-route callbacks and validates pin ranges; `kvm_arch_set_irq_inatomic()` mirrors the same behavior for atomic injection paths.
- `kvm_arch_intc_initialized()` delegates to generic `kvm_arch_irqchip_in_kernel()`.
- Study note: this file is intentionally thin glue; actual routing semantics live in `pch_pic.c` and related controller emulators.
