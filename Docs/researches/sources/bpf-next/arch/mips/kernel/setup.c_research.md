# Research: sources/bpf-next/arch/mips/kernel/setup.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/setup.c`
Purpose: Main MIPS architecture setup path: CPU probe/reporting, memory discovery/init, command line assembly, initrd/crashkernel handling, DT early setup, resource registration, and debugfs init.

Important symbols/configuration: `setup_arch`, `arch_mem_init`, `bootmem_init`, `bootcmdline_init`, `detect_memory_region`, `init_initrd/finalize_initrd`, `mips_parse_crashkernel`, `resource_init`, `setup_rng_seed`, global `cpu_data[]`, `arcs_cmdline`, `__kaslr_offset`, `kernelsp[]`, firmware args. Numerous early params: `rd_start`, `rd_size`, `mem`, `memmap`, `coherentio`, `nocoherentio`.

Dependencies/integration: Heavy ties to memblock, DT, firmware/env, initrd, crash dump, SMP setup, DMA/swiotlb, cache/page table init, debugfs, and bug-check routines.

Risks: Early boot ordering is sensitive: command line, memory maps, DT reservations, initrd sanitization, crashkernel reservation, and highmem limits all depend on sequencing. Some platform hooks (`plat_mem_setup`, `plat_swiotlb_setup`) are outside this file.

Study notes: Read in order from `setup_arch` downward; it is the central boot choreography file for MIPS.
