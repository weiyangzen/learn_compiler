# Research: sources/bpf-next/arch/arm/Kconfig.debug

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/Kconfig.debug`
- Purpose: ARM-specific debug and unwinder configuration, especially early low-level UART output and page-table/W+X inspection.
- Important symbols/config: `ARM_PTDUMP_DEBUGFS`, `ARM_DEBUG_WX`, unwinder choice (`UNWINDER_FRAME_POINTER` vs `UNWINDER_ARM`), `DEBUG_LL`, `DEBUG_UNCOMPRESS`, `EARLY_PRINTK`, `PID_IN_CONTEXTIDR`, and the large matrix of platform-specific `DEBUG_*UART*` options plus `DEBUG_UART_PHYS`/`DEBUG_UART_VIRT`.
- Dependencies/integration: `CONFIG_DEBUG_LL_INCLUDE` later selects the assembly backend consumed by `boot/compressed/debug.S` and `misc.c`; `DEBUG_UNCOMPRESS` adds decompressor debug code in `boot/compressed/Makefile`.
- Risks/study notes: the low-level debug choice is highly board-specific and wrong UART selections can silently brick early boot visibility; this file also contains a lot of address metadata that is effectively ABI-like for early boot/debug paths.
