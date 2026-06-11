# Research: sources/bpf-next/arch/x86/kvm/lapic.h

Source group: `group-000936-5b6ac41b19ac`
Grouped report: `Docs/researches/groups/group-000936-5b6ac41b19ac_research.md`

## `sources/bpf-next/arch/x86/kvm/lapic.h`

Purpose: public/internal LAPIC interface for x86 KVM. It defines LAPIC modes, timer/LAPIC state structures, fast inline predicates, and the exported function surface implemented mostly by `lapic.c`.

Important symbols/configuration:
- Mode and routing constants: `enum lapic_mode`, `APIC_BROADCAST`, `X2APIC_BROADCAST`, `APIC_SHORT_MASK`, `APIC_DEST_MASK`, `X2APIC_MSR(r)`.
- LVT layout: `enum lapic_lvt_entry`, `APIC_LVTx(x)`.
- Core state structs:
  - `struct kvm_timer`: timer mode, expiration bookkeeping, adaptive advance, pending count, HV timer usage.
  - `struct kvm_lapic`: MMIO base, I/O device node, LAPIC timer, divide count, APICv/software-enable flags, IRR/ISR caches, backing register page, PV/vAPIC state, pending INIT/SIPI events.
- Inline helpers: `kvm_lapic_set_irr()`, `kvm_lapic_get_reg()`, `lapic_in_kernel()`, `kvm_apic_hw_enabled()`, `kvm_apic_sw_enabled()`, `kvm_apic_present()`, `apic_x2apic_mode()`, `kvm_apic_mode()`, `kvm_xapic_id()`.

Dependencies:
- Includes KVM host definitions, APIC definitions, Hyper-V and SMM headers.
- Exposes static keys `kvm_has_noapic_vcpu`, `apic_hw_disabled`, `apic_sw_disabled`, tying interface semantics to jump-label fast paths.

Integration role:
- Serves as the contract used by the rest of KVM x86 code for LAPIC lifecycle, interrupt injection, LAPIC timer handling, APICv state transitions, vAPIC/PV EOI sync, and x2APIC MSR access.
- Inline predicates centralize the “is LAPIC present/enabled/in x2APIC mode?” policy, avoiding repeated raw checks on `vcpu->arch.apic_base` or `apic` pointers.

Risks:
- Many helpers depend on static-key assumptions; callers that bypass them may diverge from the intended fast/slow paths.
- `lapic_in_kernel()` can return `true` unconditionally unless `kvm_has_noapic_vcpu` is active, so code must still respect architecture setup rules.
- `kvm_lapic_set_irr()` documents an ordering requirement: set IRR before `irr_pending` to avoid racing with clear paths.

Study notes:
- This header is the best index for the LAPIC subsystem: the exported prototypes reveal the major subsystems (`state`, `delivery`, `timer`, `vapic`, `x2apic`).
- Understanding `struct kvm_lapic` fields makes `lapic.c` much easier to navigate.
