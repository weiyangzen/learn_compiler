# Research: sources/bpf-next/kernel/kexec_core.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/kexec_core.c`
Purpose: core in-kernel kexec image lifecycle and execution path. It validates segment layouts, allocates/frees staging/control pages, loads segment data into source pages or crash destinations, exposes sysctl/sysfs state, and drives the final `kernel_kexec()` transition.

Important symbols/configuration:
- Global state: `__kexec_lock`, `kexec_in_progress`, `kexec_image`, `kexec_crash_image`, `kexec_load_disabled`, per-mode load limits.
- Segment validation: `sanity_check_segment_list()` enforces page alignment, non-overlap, `bufsz <= memsz`, total load <= half RAM, crash-kernel reservation checks under `CONFIG_CRASH_DUMP`, then `accept_memory()`.
- Allocation/loading: `do_kimage_alloc_init()`, `kimage_alloc_control_pages()`, `kimage_alloc_page()`, `kimage_load_segment()`, `kimage_map_segment()`, `kimage_free()`.
- Execution/control plane: `kernel_kexec()`, sysctls `kexec_load_disabled`, `kexec_load_limit_{panic,reboot}`, sysfs attrs `loaded`, `crash_loaded`, `crash_size`, crash CMA/hotplug attrs under config gates.

Dependencies:
- Uses arch hooks heavily: `machine_kexec*`, `arch_kexec_{post_alloc_pages,pre_free_pages}`, crash reservation helpers, `accept_memory()`.
- Integrates with PM/freezer/syscore/CPU hotplug in `kernel_kexec()`.
- File-based cleanup path delegates to `kimage_file_post_load_cleanup()`.

Integration role:
- Foundation beneath both traditional and file-based kexec loaders.
- Owns the descriptor chain (`IND_DESTINATION`, `IND_SOURCE`, `IND_INDIRECTION`, `IND_DONE`) consumed by machine-specific handoff code.

Risks:
- Address arithmetic is carefully checked but still subtle around `mem + memsz`/page rounding.
- `kimage_alloc_page()` is O(N^2) worst-case due to destination/source conflict resolution.
- Crash vs normal load paths differ materially; bugs can hide behind config gates.
- `kimage_load_cma_segment()` ends with `memset(ptr, 0, mbytes)` after loop, but `mbytes` is already zero there; zero-fill behavior relies on loop/page clearing elsewhere.

Study notes:
- Trace how `image->segment[]` becomes the linked entry list via `kimage_set_destination()` and `kimage_add_page()`.
- Compare normal-load copying with crash-load direct writes; this explains why crash kernels require reserved-memory validation.
