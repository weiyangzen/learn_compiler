# Research: sources/bpf-next/mm/Kconfig

Source group: `group-003994-ec6b14c4742b`
Grouped report: `Docs/researches/groups/group-003994-ec6b14c4742b_research.md`

## `sources/bpf-next/mm/Kconfig`
- Purpose: top-level memory-management configuration menu for the kernel.
- Important configuration relevant to this subset: `ZSWAP` depends on `SWAP`, selects `CRYPTO` and `ZSMALLOC`; `ZSWAP` default compressor choice includes `ZSWAP_COMPRESSOR_DEFAULT_ZSTD` selecting `CRYPTO_ZSTD`; `ZSMALLOC`, `BALLOON`, `BALLOON_MIGRATION`, `MEMORY_HOTPLUG`, `MEMORY_FAILURE`, `TRANSPARENT_HUGEPAGE`, `MEMCG`, `USERFAULTFD`, and many allocator/debug options shape which `mm/` objects build.
- Dependencies: extensive `depends on`, `select`, and `choice` relationships wire MM features to architecture, debug, cgroup, swap, and crypto capabilities.
- Integration role: drives compilation of many files in `mm/Makefile` and feature paths in `balloon.c`, `bootmem_info.c`, and `bpf_memcontrol.c`.
- Risks: several symbols alter semantics, not just build presence. Examples in this subset include `CONFIG_BALLOON_MIGRATION` changing balloon page type/ops, `CONFIG_ZSWAP` selecting compression backends, and hotplug-related symbols affecting bootmem metadata lifetimes.
- Study notes: for this work item, follow `CONFIG_ZSWAP`, `CONFIG_ZSMALLOC`, `CONFIG_BALLOON`, `CONFIG_BALLOON_MIGRATION`, `CONFIG_HAVE_BOOTMEM_INFO_NODE`, `CONFIG_MEMCG`, and `CONFIG_BPF_SYSCALL` into the implementation files.
