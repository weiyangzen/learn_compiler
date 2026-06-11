# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_free_list.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_free_list.c`
- Purpose: implements PM free-list lifecycle for the PowerVR DRM driver: validate userspace create args, bind the list to a protected GEM buffer, create the matching firmware-side structure, grow it with backing pages, and handle firmware grow/reconstruct callbacks.
- Important symbols/configuration: `FREE_LIST_ENTRY_SIZE`, `FREE_LIST_ALIGNMENT`, device-specific minimums via `pvr_get_free_list_min_pages()`, `calculate_free_list_ready_pages[_locked]()`, `pvr_free_list_grow()`, `pvr_free_list_process_grow_req()`, `pvr_free_list_process_reconstruct_req()`.
- Dependencies: uses VM lookup/object resolution (`pvr_vm_context_lookup()`, `pvr_vm_find_gem_object()`), GEM allocation/mapping (`pvr_gem_object_create/vmap/vunmap/get_dma_addr`), FW object helpers (`pvr_fw_object_create_and_map`, `pvr_fw_structure_cleanup`), xarray ID allocation, and HWRT linkage through `hwrt_list`.
- Integration role: this is the host-side owner of firmware freelist state. HWRT datasets consume its FW object address, firmware sends grow/reconstruct requests keyed by `fw_id`, and cleanup synchronizes with firmware before object destruction.
- Risks: concurrency is delicate around `current_pages`/`ready_pages`; `pvr_free_list_process_grow_req()` updates counters partly outside the mutex; reconstruction rewrites firmware-visible state in place; correctness depends on alignment, DMA page iteration, and preserving the invariant that reserved `ready_pages` are subtracted from host-visible free capacity.
- Study notes: follow the create path `pvr_free_list_create()` -> FW object init -> initial `grow()`, then compare the two firmware callback paths: grow request consumes `ready_pages`, reconstruct rebuilds from `mem_block_list` and resets attached HWRT state.
