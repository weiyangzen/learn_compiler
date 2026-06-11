# Research: sources/bpf-next/lib/vdso/datastore.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/vdso/datastore.c`
Purpose: allocates, initializes, and faults in shared vDSO data pages (`[vvar]`) for time, RNG, and optional arch-specific data. It turns static initdata into runtime pages that can be mapped to userspace.

Important symbols/config: `vdso_initdata`, exported pointers `vdso_k_time_data`, `vdso_k_rng_data`, `vdso_k_arch_data`, `vdso_setup_data_pages()`, `vvar_fault()`, `vdso_vvar_mapping`, and `vdso_install_vvar_mapping()`. Feature blocks are gated by `CONFIG_GENERIC_GETTIMEOFDAY`, `CONFIG_VDSO_GETRANDOM`, and `CONFIG_ARCH_HAS_VDSO_ARCH_DATA`.

Dependencies/integration: depends on VDSO datapage layout constants, MM fault handling, time namespaces, and special VM mappings. `vvar_fault()` is the core integration point between kernel-maintained data pages and user mappings.

Risks/study notes: the comment explicitly rejects folios because time namespaces can reorder pages in userspace mappings. `split_page()` refcounting is important because pages are later mapped individually rather than as a compound allocation.
