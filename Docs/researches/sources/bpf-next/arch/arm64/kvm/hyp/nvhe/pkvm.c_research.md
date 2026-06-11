# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/pkvm.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/pkvm.c`
- Purpose: pKVM VM/vCPU lifecycle, handle table, protected-VM feature sanitization, donated metadata memory management, teardown, and protected guest HVC services.
- Important symbols/config: global `loaded_hyp_vcpu`, `vm_table`, `vm_table_lock`, `HANDLE_OFFSET`; lifecycle APIs `__pkvm_reserve_vm()`, `__pkvm_init_vm()`, `__pkvm_init_vcpu()`, `__pkvm_start_teardown_vm()`, `__pkvm_finalize_teardown_vm()`; feature init in `pkvm_init_features_from_host()`, `pkvm_vcpu_init_traps()`, `kvm_init_pvm_id_regs()`; guest paravirt HVC handler `kvm_handle_pvm_hvc64()`.
- Dependencies/integration: depends on memory ownership helpers, VM table locking, host pinned `struct kvm`/`struct kvm_vcpu`, SVE pinning, and guest run path in `switch.c`.
- Risks/study notes: publication ordering uses `smp_store_release()`/`smp_load_acquire()` for vCPU slots; handle-table entries can be `RESERVED_ENTRY` before full init; teardown requires zero refcount on the hyp VM object; protected guest memshare/unshare HVCs are tightly coupled to ownership transitions in `mem_protect.c`.
