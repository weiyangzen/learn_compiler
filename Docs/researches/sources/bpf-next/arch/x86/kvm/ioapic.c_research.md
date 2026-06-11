# Research: sources/bpf-next/arch/x86/kvm/ioapic.c

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/ioapic.c`
- Purpose: in-kernel IOAPIC emulation, including MMIO register model, redirection table programming, IRQ line state tracking, delivery to LAPICs, RTC-specific EOI coalescing, and mask notifier infrastructure.
- Important symbols/configuration: `ioapic_read_indirect()` / `ioapic_write_indirect()` implement IOREGSEL/IOWIN semantics; `ioapic_set_irq()` manages IRR, coalescing, edge-vs-level behavior, and lazy EOI refresh under APICv; `ioapic_service()` translates a redirection entry into `kvm_lapic_irq`; `kvm_ioapic_update_eoi()` clears `remote_irr` and may reinject deferred level interrupts; RTC helpers (`rtc_irq_*`) track guest EOIs manually for IRQ8.
- Dependencies: deeply integrated with LAPIC delivery helpers, irq routing, irqfd resampler/mask notifier paths, workqueues, and KVM MMIO bus registration. It assumes knowledge of APIC delivery modes and KVM’s in-kernel irqchip lifecycle.
- Integration role: primary GSI-to-LAPIC router for full irqchip mode. It backs MMIO accesses at the default IOAPIC base, feeds scan requests for EOI-exitmap calculation, and supports state migration via `kvm_get_ioapic()` / `kvm_set_ioapic()`.
- Risks: several edge cases are explicitly handled because guests rely on them: unmasking a stale level IRQ while the device has already deasserted, APICv hiding EOIs for edge interrupts, RTC drift caused by coalesced IRQ8, and interrupt storms causing delayed reinjection. State updates and notifier callbacks run under a spinlock with deliberate unlock/lock windows around notifier invocation.
- Study notes: focus on the distinction between `irr`, `irr_delivered`, and `remote_irr`. `irr` is pending line state, `remote_irr` gates level-trigger reinjection after guest EOI, and `irr_delivered` helps migration/state export avoid replaying already-delivered edge interrupts.
