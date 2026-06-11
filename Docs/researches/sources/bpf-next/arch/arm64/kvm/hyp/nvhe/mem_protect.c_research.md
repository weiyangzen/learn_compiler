# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/mem_protect.c

Source group: `group-000737-4c5140e6d8a0`
Grouped report: `Docs/researches/groups/group-000737-4c5140e6d8a0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/mem_protect.c`
- Purpose: core pKVM ownership/state machine for host, hyp, and guest pages plus host stage-2 management and host-fault handling.
- Important symbols/config: global `host_mmu`, `host_s2_pool`, `current_vm`; lock helpers `host_lock_component()`, `guest_lock_component()`, `hyp_lock_component()`; host/guest stage-2 init via `kvm_host_prepare_stage2()` and `kvm_guest_prepare_stage2()`; ownership APIs such as `__pkvm_host_share_hyp()`, `__pkvm_host_donate_guest()`, `__pkvm_host_share_guest()`, `__pkvm_guest_share_host()`, `__pkvm_host_force_reclaim_page_guest()`; debug selftest behind `CONFIG_NVHE_EL2_DEBUG`.
- Dependencies/integration: built on `kvm_pgtable`, hyp page metadata, memblock inventory, fixmap helpers, VM table lookup, and trap reinjection (`inject_host_exception`). It is the main enforcement layer behind FF-A proxying, donated-memory setup, guest sharing, and host abort repair.
- Risks/study notes: lock ordering matters (`host` then `hyp`/`guest`); invalid-PTE annotations encode ownership metadata, so bitfield changes are ABI-sensitive; `host_stage2_force_pte_cb()` exists to avoid losing ownership state via block mapping collapse; selftest documents the intended state transitions and is worth reading first.
