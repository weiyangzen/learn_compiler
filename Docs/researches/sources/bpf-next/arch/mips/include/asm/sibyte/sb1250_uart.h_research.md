# Research: sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_uart.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sibyte/sb1250_uart.h`
- Purpose: DUART register map and field definitions for character size, parity, stop bits, channel modes, commands, interrupts, GPIO-like pins, and optional FIFO-full interrupt control.
- Important symbols: mode register helpers (`V_DUART_BITS_PER_CHAR_*`, parity mode values), command encodings (`K_DUART_MISC_CMD_*`), interrupt masks/status groups for A/B channels, and baud formula `V_DUART_BAUD_RATE(x)`.
- Integration: supports serial console and runtime UART drivers on Sibyte platforms; the header exposes the exact software-visible programming model of the DUART block.
- Risks/study notes: several reserved-bit macros explicitly say “must be zero”; consumers must preserve/reset them correctly. `V_DUART_BAUD_RATE(x)` bakes in a 100 MHz clock assumption, so platform clock mismatches would need a different formula upstream.
