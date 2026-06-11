# Research: sources/bpf-next/arch/powerpc/kexec/file_load_64.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/file_load_64.c`
- Purpose: PPC64-specific `kexec_file_load` support: memory-range policy, kdump ELF/FDT preparation, purgatory patching, and cleanup.
- Important symbols/config:
  - Loader table: `kexec_file_loaders[] = { &kexec_elf64_ops, NULL }`.
  - `arch_check_excluded_range()` checks `image->arch.exclude_ranges`.
  - Kdump usable-memory machinery: `struct umem_info`, `check_realloc_usable_mem()`, `add_usable_mem()`, `kdump_setup_usable_lmb()`, `add_usable_mem_property()`, `update_usable_mem_fdt()`.
  - Crash segment loaders: `load_backup_segment()`, `load_elfcorehdr_segment()`, `load_crashdump_segments_ppc64()`.
  - Purgatory PPC64 extras: `setup_purgatory_ppc64()` sets `run_at_load`, `backup_start`, and optional OPAL symbols.
  - FDT sizing: `cpu_node_size()`, `kdump_extra_fdt_size_ppc64()`, `kexec_extra_fdt_size_ppc64()`.
  - FDT mutation: `copy_property()`, `update_pci_dma_nodes()`, `setup_new_fdt_ppc64()`.
  - Lifecycle hooks: `arch_kexec_kernel_image_probe()`, `arch_kimage_file_post_load_cleanup()`.
- Dependencies/integration:
  - Bridges generic file loader with OF tree, DRMEM, RTAS/OPAL reservations, PLPKS, crash memory helpers from `ranges.c`, and FDT helpers from `core_64.c`.
  - `setup_new_fdt_ppc64()` is the main place where crash usable-memory policy becomes boot-visible ABI.
- Risks:
  - Many approximate sizing heuristics for FDT/elfcorehdr hotplug headroom.
  - `cpu_node_size()` assumes per-CPU node size is stable for system lifetime.
  - Property/path reconstruction for memory nodes can fail on unusual DT layouts.
- Study notes:
  - Read in three passes: crash segment creation, FDT sizing, then FDT mutation.
  - The kdump memory restriction logic is one of the core PPC64-specific behaviors here.
