# Research: sources/bpf-next/arch/csky/kernel/setup.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/setup.c`
Owns early memory and platform initialization after first assembly handoff. It reserves kernel/FDT/initrd memory, computes lowmem/highmem bounds, initializes MMU state, fixes up DMA and kmap/fixmap, calls `setup_smp`, and defines `csky_start` which clears `.bss`, computes `va_pa_offset`, initializes traps, scans DT, and enters `start_kernel`. Integration is the central boot C path; risks are memory-limit calculations (`LOWMEM_LIMIT`, `SSEG_SIZE`) and DT/initrd physical-address assumptions.
