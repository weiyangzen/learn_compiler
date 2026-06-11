# Research: sources/bpf-next/arch/x86/kvm/ioapic.h

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/ioapic.h`
- Purpose: IOAPIC internal declarations, redirection entry layout, RTC tracking state, mask notifier API, and lifecycle prototypes.
- Important symbols/configuration: `union kvm_ioapic_redirect_entry` mirrors hardware redirection bits; `struct rtc_status` tracks which vCPUs currently owe EOI for RTC delivery; `struct kvm_ioapic` holds MMIO device state, IRQ line states, delayed EOI work, `irr_delivered`, and an SRCU-protected mask-notifier list; `ioapic_in_kernel()` aliases full irqchip mode.
- Dependencies: depends on `linux/kvm_host.h`, `kvm/iodev.h`, and `irq.h`; consumers also need KVM IRQ routing and LAPIC destination semantics.
- Integration role: shared contract between IOAPIC emulation and generic IRQ code, especially for notifier registration, EOI updates, IOAPIC state save/restore, and vector scanning.
- Risks: redirection entry bitfield layout is ABI-sensitive to the emulation logic. `mask_notifier_list` has split locking rules: writes under `irq_lock`, reads under `irq_srcu`.
- Study notes: this header is the best compact reference for what persistent state the IOAPIC emulation considers authoritative.
