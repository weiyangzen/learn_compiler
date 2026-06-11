# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv_uvmem.c

Source group: `group-000830-7a5e12d9ff3d`
Grouped report: `Docs/researches/groups/group-000830-7a5e12d9ff3d_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv_uvmem.c`
- Purpose: secure-memory management for Ultravisor-backed secure guests. It tracks guest GFNs as normal/shared/secure and migrates pages between normal RAM and device-private “secure-page shadow” memory.
- Important symbols/config: per-GFN flags `KVMPPC_GFN_UVMEM_PFN`, `KVMPPC_GFN_MEM_PFN`, `KVMPPC_GFN_SHARED`; per-slot tracking in `struct kvmppc_uvmem_slot`; device-page private metadata in `struct kvmppc_uvmem_page_pvt`; user-visible entry points `kvmppc_h_svm_init_start/done/abort`, `kvmppc_h_svm_page_in/out`. The code assumes `PAGE_SHIFT` granularity only.
- Dependencies/integration: tied to KVM memslots, `migrate_vma_*`, `dev_pagemap`, UV APIs (`uv_register_mem_slot`, `uv_page_in`, `uv_page_out`, `uv_svm_terminate`), MM/VMA walking, and a global secure-memory bitmap/pool initialized by `kvmppc_uvmem_init()`.
- Risks: locking order is critical (`srcu` -> `mmap_lock` -> `uvmem_lock`), and the 64K-only assumption is baked into control flow. Visible bug risk: the rollback loop in `kvmppc_h_svm_init_start()` calls `__kvmppc_uvmem_memslot_delete(kvm, memslot)` inside iteration over `m`, which looks like it deletes the wrong slot during partial failure cleanup.
- Study notes: separate the control plane (VM state transition, memslot registration) from the data plane (page-in/page-out migration). `migrate_to_ram` and `folio_free` are the key device-private hooks.
