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

## `sources/bpf-next/arch/x86/kvm/mmu.h`

Purpose: shared x86 KVM MMU definitions and inline helpers for shadow/TDP MMU behavior, paging permission checks, GPA/GFN calculations, and root/MMU state management.

Important symbols/configuration:
- Page-table bit definitions: `PT_PRESENT_MASK`, `PT_WRITABLE_MASK`, `PT_USER_MASK`, `PT_PAGE_SIZE_MASK`, `PT64_NX_MASK`, PAT-related bits.
- Role-bit masks: `KVM_MMU_CR4_ROLE_BITS`, `KVM_MMU_CR0_ROLE_BITS`, `KVM_MMU_EFER_ROLE_BITS`; these define which guest control bits affect MMU role selection/caching.
- Address/level helpers: `rsvd_bits()`, `kvm_mmu_max_gfn()`, `gfn_to_index()`, `kvm_mmu_slot_lpages()`, `kvm_gfn_direct_bits()`, `kvm_is_addr_direct()`, `kvm_is_gfn_alias()`.
- MMU load helpers: `kvm_mmu_reload()`, `kvm_mmu_load_pgd()`, `kvm_mmu_refresh_passthrough_bits()`.
- Permission logic: `permission_fault()` combines page-table access bits, SMAP/AC behavior, implicit-access semantics, and PKRU-based protection key checks into a synthesized page-fault error result.
- Nested translation helpers: `translate_nested_gpa()`, `kvm_translate_gpa()`.

Dependencies:
- Depends on KVM/x86 register and CPUID helpers from `kvm_cache_regs.h`, `x86.h`, and `cpuid.h`.
- Relies on global MMU/runtime state such as `tdp_enabled`, `kvm_host.maxphyaddr`, `tdp_mmu_enabled`, and architecture callbacks via `kvm_x86_call()`.

Integration role:
- Provides the low-level invariants used across KVM MMU implementations, especially around permission checking and deciding when MMU roots or metadata must be refreshed.
- The inline logic is performance-critical: many paths are hot in page fault handling, CR3/PCID interpretation, and root-page loading.

Risks:
- `kvm_mmu_max_gfn()` intentionally uses host `MAXPHYADDR` for TDP; this is a correctness choice with nested-virtualization implications and must stay aligned with the surrounding MMU model.
- `permission_fault()` is dense and encodes subtle x86 semantics for SMAP, implicit accesses, and PKRU. Small changes can silently break fault classification.
- `kvm_mmu_refresh_passthrough_bits()` has explicit exceptions for nested MMUs versus guest MMU; confusing those cases would corrupt access-right decisions.

Study notes:
- Treat this as a policy header, not just constants: the inline functions encode core MMU behavior.
- `permission_fault()` is the highest-value function to study first if investigating guest page-fault correctness.

