# Research: sources/bpf-next/arch/sparc/kernel/head_32.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/head_32.S`
Purpose: SPARC32 early boot and relocation code from PROM entry to `sparc32_start_kernel()`. Important symbols: `gokernel`, relocation/high-memory remap logic, `copy_prom_lvl14`, `continue_boot`, 7-window patching, `trapbase`, boot header fields (`HdrS`, ramdisk/root data), `no_sun4u_here`. Dependencies: PROM vectors, SRMMU/LEON/Viking MMU registers, trap-table includes, many patch points in trap/window code. Integration role: detects machine class, remaps the kernel to `KERNBASE` if needed, initializes CPU/window/trap state, patches CPU-dependent code, zeros BSS, installs Linux trap table, then jumps into C. Risks/study notes: this file encodes multiple platform bring-up paths and runtime binary patching; moving symbols or trap fragments can silently break relocation assumptions.
