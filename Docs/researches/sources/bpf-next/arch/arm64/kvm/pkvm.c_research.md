# Research: sources/bpf-next/arch/arm64/kvm/pkvm.c

Source group: `group-000739-10556196d780`
Grouped report: `Docs/researches/groups/group-000739-10556196d780_research.md`

## `sources/bpf-next/arch/arm64/kvm/pkvm.c`
Purpose: protected-KVM host/VM lifecycle and the pKVM-specific stage-2 mapping backend.

Important symbols/configuration:
- Early reservation: `kvm_hyp_reserve()`, `register_memblock_regions()`, globals `hyp_mem_base`/`hyp_mem_size`.
- VM/vCPU creation/destruction: `pkvm_init_host_vm()`, `__pkvm_create_hyp_vm()`, `__pkvm_create_hyp_vcpu()`, `__pkvm_destroy_hyp_vm()`.
- Finalization: `finalize_pkvm()` and `pkvm_drop_host_privileges()` via `device_initcall_sync`.
- Mapping tracker: interval-tree `struct pkvm_mapping` with `INTERVAL_TREE_DEFINE(...)`.
- Stage-2 ops: `pkvm_pgtable_stage2_map/unmap/wrprotect/flush/test_clear_young/relax_perms/...`.

Dependencies/integration:
- Uses `kvm_call_hyp_nvhe()` for all EL2-side ownership changes.
- Hooks into KVM stage-2 page-table plumbing through `pkvm_pgtable_stage2_*`.
- Coordinates with memblock, kmemleak, hyp memcache accounting, and VM config locks.

Risks:
- Protected and non-protected pKVM flows diverge sharply: donate/reclaim for protected VMs vs share/unshare for others.
- Mapping size/protection constraints are strict and enforced with warnings/errors.
- Some stage-2 helper hooks are intentionally unsupported stubs (`*_free_unlinked`, `*_split`, `*_create_unlinked`).

Study notes:
- Separate lifecycle logic from mapping logic.
- The interval tree is the key host-side record of pages shared or donated to EL2.
