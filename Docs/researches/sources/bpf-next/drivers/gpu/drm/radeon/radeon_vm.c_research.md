# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_vm.c

Source group: `group-001792-ab09d1815d36`
Grouped report: `Docs/researches/groups/group-001792-ab09d1815d36_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_vm.c`
Implements Cayman+ GPUVM management: VMID allocation/flush/fencing, BO-to-VM bookkeeping, page-directory/page-table allocation, PTE/PDE updates via DMA IBs, and cleanup of freed/invalid mappings. Key symbols include `radeon_vm_grab_id`, `radeon_vm_flush`, `radeon_vm_bo_set_addr`, `radeon_vm_update_page_directory`, `radeon_vm_bo_update`, `radeon_vm_clear_freed`, and `radeon_vm_init`/`fini`.

Dependencies span interval trees, reservation/fence sync, TTM resources, BO/GART helpers, ASIC VM hooks, and tracepoints. Major study notes: mappings are tracked in page units inside `bo_va->it`, PT updates may use fragment flags for పెద్ద pages (64 KiB or 256 KiB fragments depending on family), invalid/unmap paths synchronize against `last_id_use`, and many functions require both BO reservation and VM mutex discipline to be correct.
