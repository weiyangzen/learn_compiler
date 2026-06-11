# Research: sources/bpf-next/arch/arm/kernel/debug.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/debug.S`
Purpose: core low-level ARM debug output routines (`printascii`, `printch`, `printhex*`) used before normal consoles work. Important symbols/config: includes `CONFIG_DEBUG_LL_INCLUDE` unless semihosting, MMU-aware `addruart_current`, newline `\n` to `\r\n` handling, optional flow control, and semihosting alternate implementation. Dependencies/integration: all SoC-specific debug headers must supply the UART macro contract used here. Risks/study: central early-debug path; hangs usually trace back to backend macro behavior or bad MMU phys/virt selection.
