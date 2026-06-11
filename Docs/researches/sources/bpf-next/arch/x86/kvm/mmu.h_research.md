# Research: sources/bpf-next/arch/x86/kvm/mmu.h

Source group: `group-000936-5b6ac41b19ac`
Grouped report: `Docs/researches/groups/group-000936-5b6ac41b19ac_research.md`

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
