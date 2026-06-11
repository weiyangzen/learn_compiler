# Research: sources/bpf-next/include/linux/execmem.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/execmem.h`
Abstraction for allocating executable or exec-coupled memory. It defines allocation types (`EXECMEM_MODULE_TEXT`, `EXECMEM_KPROBES`, `EXECMEM_BPF`, `EXECMEM_MODULE_DATA`), range flags, architecture-provided `struct execmem_range`/`execmem_info`, allocation/free APIs, ROX restoration hooks, optional `execmem_vmap()`, and `execmem_is_rox()`. Dependencies include module loader types, KASAN configuration for `MODULE_ALIGN`, MMU-specific virtual mapping, and optional `CONFIG_ARCH_HAS_EXECMEM_ROX`. Integration is shared by modules, BPF JIT, ftrace, kprobes, and any arch-specific executable allocator. Risks are security/perms sensitive: wrong type/range selection affects W^X, large-page ROX caching, and shadow-memory alignment.
