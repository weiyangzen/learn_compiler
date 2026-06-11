# Research: sources/bpf-next/arch/arm64/kvm/vmid.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/kvm/vmid.c`
Implements KVM VMID allocation/generation rollover, closely modeled on the arm64 ASID allocator but with VMID-specific choices like immediate global context flush on rollover. Key symbols are `vmid_generation`, `vmid_map`, per-CPU `active_vmids`/`reserved_vmids`, `new_vmid()`, and `kvm_arm_vmid_update()`; it integrates with hyp TLB invalidation via `__kvm_flush_vm_context`. Main risks are rollover races, preserving reserved VMIDs across CPUs, and the assumption that there are more VMIDs than CPUs; study together with `arch/arm64/mm/context.c` since the algorithms intentionally mirror one another.
