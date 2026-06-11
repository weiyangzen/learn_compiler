# Research: sources/bpf-next/arch/x86/kvm/kvm_cache_regs.h

Source group: `group-000935-91bf9a93501f`
Grouped report: `Docs/researches/groups/group-000935-91bf9a93501f_research.md`

## `sources/bpf-next/arch/x86/kvm/kvm_cache_regs.h`
- Purpose: inline helpers for KVM’s vCPU register cache, control-register reads, guest-mode tracking, and common GPR accessors.
- Important symbols/configuration: `BUILD_KVM_GPR_ACCESSORS()` generates `kvm_rax_read()`-style helpers; `kvm_register_is_available()/mark_dirty()` operate on `regs_avail`/`regs_dirty`; `kvm_register_test_and_mark_available()` is the noinstr-safe fast-path helper; `kvm_read_cr0_bits()`, `kvm_read_cr4_bits()`, `kvm_read_cr3()` selectively pull from hardware cache depending on guest-owned bits; `enter_guest_mode()` / `leave_guest_mode()` toggle `HF_GUEST_MASK` and handle deferred EOI exitmap reloads.
- Dependencies: depends on `kvm_x86_call(cache_reg)` and architecture-owned register/cache fields in `struct kvm_vcpu_arch`. It also assumes lockdep/task-context semantics for caching assertions.
- Integration role: performance-critical header used across x86 KVM to avoid unnecessary VMCS/VMCB reads and to centralize register access invariants.
- Risks: interrupt-context usage is intentionally restricted because cache state transitions are not atomic; only PMI/NMI guest-exit paths are exempt. Misuse can lead to stale or clobbered register state. The “raw” helpers intentionally bypass mode-width truncation semantics and are easy to misuse.
- Study notes: the key mental model is the two-bit state machine documented in comments: unavailable/in-hardware vs available/in-memory vs dirty needing writeback.
