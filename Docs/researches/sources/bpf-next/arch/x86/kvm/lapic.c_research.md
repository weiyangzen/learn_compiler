# Research: sources/bpf-next/arch/x86/kvm/lapic.c

Source group: `group-000936-5b6ac41b19ac`
Grouped report: `Docs/researches/groups/group-000936-5b6ac41b19ac_research.md`

## `sources/bpf-next/arch/x86/kvm/lapic.c`

Purpose: main x86 KVM local APIC implementation. It virtualizes LAPIC register state, interrupt delivery, APIC/x2APIC MMIO/MSR access, INIT/SIPI/IPI routing, EOI behavior, APICv interactions, and LAPIC timer emulation using either software `hrtimer` or hardware-assisted timers.

Important symbols/configuration:
- Module params: `lapic_timer_advance` enables adaptive early firing for TSC-deadline timers; `vector_hashing_enabled` selects hashed lowest-priority destination picking.
- Register/state helpers: `kvm_lapic_set_reg*()`, `kvm_lapic_get_reg64()`, `kvm_lapic_readable_reg_mask()`, `kvm_lapic_reg_read()`, `kvm_lapic_reg_write()`.
- APIC map machinery: `kvm_recalculate_apic_map()`, `kvm_recalculate_phys_map()`, `kvm_recalculate_logical_map()`, `kvm_apic_map_get_logical_dest()`. These maintain optimized physical/logical destination lookup tables and inhibit APICv on aliasing or APIC ID mismatch.
- Interrupt delivery: `__kvm_irq_delivery_to_apic_fast()`, `__kvm_irq_delivery_to_apic()`, `kvm_apic_match_dest()`, `__apic_accept_irq()`, `kvm_apic_send_ipi()`, `kvm_pv_send_ipi()`.
- IRR/ISR/PPR: `__kvm_apic_update_irr()`, `apic_clear_irr()`, `apic_set_isr()`, `apic_clear_isr()`, `__apic_update_ppr()`.
- Timer path: `start_sw_tscdeadline()`, `start_sw_period()`, `start_hv_timer()`, `restart_apic_timer()`, `apic_timer_expired()`, `kvm_wait_lapic_expire()`, `adjust_lapic_timer_advance()`.
- Guest interface: xAPIC MMIO handlers `apic_mmio_read()/write()`, x2APIC MSR handlers `kvm_x2apic_msr_read()/write()`, Hyper-V vAPIC MSR helpers, PV EOI helpers, state save/restore `kvm_apic_get_state()/set_state()`.

Dependencies:
- Heavy dependence on KVM core types and callbacks: `struct kvm`, `struct kvm_vcpu`, `kvm_x86_ops`, request bits like `KVM_REQ_EVENT`, APICv hooks, nested/SMM/Hyper-V/Xen helpers.
- Uses IRQchip/IOAPIC integration via `ioapic_in_kernel()`, `kvm_ioapic_update_eoi()`, split-irqchip exit requests.
- Uses Linux concurrency primitives: RCU for `kvm->arch.apic_map`, atomics for dirty/pending flags, mutex for map rebuild, static keys for fast-path disabled checks, `hrtimer` for timer emulation.

Integration role:
- This is the concrete backend behind declarations in `lapic.h` and the LAPIC-facing portions of x86 KVM execution.
- It bridges guest-observable APIC semantics with host delivery engines: software emulation, APICv/posted interrupt acceleration, Hyper-V enlightened behaviors, and in-kernel/userspace IOAPIC modes.
- APIC map state is also used as an optimization gate for APICv; failures in 1:1 ID mapping or logical routing disable APICv-related fast paths.

Risks:
- Concurrency is subtle: APIC map dirty/in-progress state, IRR/ISR races, PV EOI host/guest coordination, and APICv transitions all rely on careful ordering.
- Architectural quirks are explicitly encoded: x2APIC broadcast rewrite, suppress-EOI-broadcast advertising, hotplug/x2APIC ID hacks, xAPIC/x2APIC alias behavior. These are easy places for regressions.
- Timer code mixes guest TSC, host `ktime`, hardware timers, and adaptive advance; scaling-ratio handling and periodic catch-up prevention are correctness-sensitive.
- State restore is nontrivial: `kvm_apic_state_fixup()` rewrites x2APIC ID/LDR/ICR format for compatibility, so ABI behavior depends on mode and `kvm->arch.x2apic_format`.

Study notes:
- Read in layers: register access and state bits first, then interrupt routing, then timer logic, then state save/restore and PV features.
- The APIC map rebuild path is central for performance and correctness; track when writes mark `apic_map_dirty`.
- For timer behavior, follow `APIC_LVTT` writes -> `apic_update_lvtt()` -> `start_apic_timer()` -> expiration/injection paths.
