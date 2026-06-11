# Research: sources/bpf-next/arch/openrisc/kernel/head.S

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/head.S`
- Purpose: reset vector table, early boot, MMU/cache bring-up, boot/real TLB miss handlers, emergency UART debugging, secondary CPU bootstrap.
- Important symbols: `EXCEPTION_HANDLE`, `_start`, `_flush_tlb`, `_ic_enable`, `_dc_enable`, `boot_{d,it}lb_miss_handler`, `dtlb_miss_handler`, `itlb_miss_handler`, `_emergency_*`.
- Dependencies/integration: depends on linker script placement, `asm-offsets.h`, early FDT setup, `current_pgd`, per-CPU current-thread storage, and fixed exception vector addresses.
- Risks/study notes: extremely hardware-coupled and full of physical/virtual address transitions. Self-modifies exception vectors later in `mm/init.c`. Several code paths assume two-level page tables, 8 KiB pages, and specific TLB encodings. Debug UART routines can perturb normal early console.
