# Research: sources/bpf-next/arch/arm/boot/compressed/debug.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/debug.S`
- Purpose: provides `putc` for decompressor debug output, either through platform low-level UART macros or semihosting.
- Important symbols/config: `ENTRY(putc)`, `CONFIG_DEBUG_LL_INCLUDE`, `CONFIG_DEBUG_UART_FLOW_CONTROL`, and semihosting path with `semi_writec_buf`.
- Dependencies/integration: selected by `CONFIG_DEBUG_UNCOMPRESS`; depends on the Kconfig-selected debug backend include and is used by `misc.c`/`head.S` debug flows.
- Risks/study notes: semihosting requires a debugger/emulator that traps the special SVC/BKPT; wrong low-level UART backend means silent early boot.
