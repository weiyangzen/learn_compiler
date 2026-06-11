# Research: sources/bpf-next/arch/s390/kernel/setup.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/setup.c`
Purpose: the main s390 architecture setup path, covering console selection, memory reservation/initialization, lowcore setup, AMODE31 relocation, crashkernel/initrd handling, randomness/control-program setup, and early machine-specific initialization.

- Global boot/ABI state includes console selectors, AMODE31 reference pointers, preserved bootdata like `vm_layout`, `stfle_fac_list`, `oldmem_data`, vmalloc bounds, lowcore pointer array, and various reserved-memory trackers.
- Console setup combines command-line parsers (`condev=`, `conmode=`), environment defaults (`conmode_default()` distinguishes z/VM, KVM, native), and `set_preferred_console()`.
- Memory setup is staged: reserve decompressor page tables, lowcore, kernel, initrd, certificate list, physmem info; ingest physmem ranges into memblock; set `max_pfn`/`high_memory`; initialize storage keys; reserve crashkernel and resources; reserve lowcore and identity-mapped critical areas.
- `relocate_amode31_section()` moves the AMODE31 section to reserved low memory and rewrites all `.amode31.refs`; `setup_cr()` then repoints CR2/CR5/CR15 to relocated AMODE31 tables.
- `setup_lowcore()` allocates/initializes the boot CPU lowcore, stacks, restart metadata, timer/accounting fields, absolute-lowcore mirrors, and installs the prefix.
- `setup_arch()` orchestrates the full order-sensitive boot flow, including IPL/setup info, memblock population, paging init, CPU/NUMA/topology detection, console defaults, alternatives/nospec init, dump support, and entropy collection.
- Risks: this file is heavily order-dependent; many actions must happen before memblock resize, before paging, or after AMODE31 relocation. It also contains firmware/hypervisor-specific assumptions around IPL, DIAG calls, and console probing.
