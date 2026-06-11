# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/setup.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/setup.c`
- Purpose: orchestrates pKVM bootstrap after early EL2 entry by dividing reserved memory, rebuilding mappings, initializing allocators/page tables, fixing ownership metadata, enabling FF-A proxying, and publishing the VM table.
- Important symbols/config: memory slices `vmemmap_base`, `vm_table_base`, `hyp_pgt_base`, `host_s2_pgt_base`, `selftest_base`, `ffa_proxy_pages`; `divide_memory_pool()`, `recreate_hyp_mappings()`, `fix_host_ownership()`, `fix_hyp_pgtable_refcnt()`, `__pkvm_init_finalise()`, `__pkvm_init()`.
- Dependencies/integration: consumes early allocator, `mm.c`, `mem_protect.c`, `pkvm.c`, FF-A init, and per-CPU `kvm_init_params`. `__pkvm_init()` ends by calling idmapped `__pkvm_init_switch_pgd`.
- Risks/study notes: ordering is critical: vmemmap must be backed before installing the real allocator, host stage-2 must exist before fixing ownership, and host return from `__pkvm_init_finalise()` is non-returning. This file is the best high-level roadmap of pKVM bring-up.
