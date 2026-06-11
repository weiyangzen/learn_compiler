# Research: sources/bpf-next/arch/arm64/mm/init.c

Source group: `group-000743-32f37d6acb95`
Grouped report: `Docs/researches/groups/group-000743-32f37d6acb95_research.md`

## `sources/bpf-next/arch/arm64/mm/init.c`
- Purpose: early arm64 memory-init path, covering memblock shaping, DMA zone limits, crashkernel reservation, initrd reintroduction, SWIOTLB policy, and execmem module-placement setup. This is the top-level bridge from firmware-discovered RAM to kernel MM state.
- Important symbols/config: `memstart_addr`, `arm64_dma_phys_limit`, `memory_limit`, `arm64_memblock_init()`, `bootmem_init()`, `arch_mm_preinit()`, and `execmem_arch_setup()`. Behavior pivots on `CONFIG_ZONE_DMA`, `CONFIG_ZONE_DMA32`, `CONFIG_CRASH_RESERVE`, `CONFIG_BLK_DEV_INITRD`, `CONFIG_EXECMEM`, `CONFIG_KVM`, and page-size-specific `ARM64_MEMSTART_SHIFT`.
- Dependencies/integration: uses `memblock`, `acpi_iort_dma_get_max_cpu_address()`, `of_dma_get_max_cpu_address()`, NUMA init, KVM hyp reservation, `dma_contiguous_reserve()`, and SWIOTLB. `execmem_arch_setup()` feeds executable-memory placement for modules, kprobes, and BPF through `struct execmem_info`.
- Risks/study notes: the linear-map sizing logic clips RAM and may move `memstart_addr`; understanding failures requires following `vabits_actual`, `_PAGE_OFFSET()`, and `PAGE_END`. The module window logic is relocation-range-sensitive (`128M` direct branch vs `2G` PLT), so it matters for kernel/module/BPF text placement.
