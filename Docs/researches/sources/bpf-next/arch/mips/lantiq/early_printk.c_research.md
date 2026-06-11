# Research: sources/bpf-next/arch/mips/lantiq/early_printk.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/early_printk.c`
Purpose: early console output for Lantiq ASC UART before full driver init.

Important symbols/configuration: `prom_putchar()` spins on `LTQ_ASC_FSTAT` TX fullness and writes via `LTQ_ASC_TBUF`; endian-specific transmit buffer address handling is encoded with `#ifdef __BIG_ENDIAN`.

Dependencies/integration: relies on `LTQ_EARLY_ASC` and `ltq_r32/ltq_w8` MMIO helpers from SoC headers; used by generic early printk path.

Risks: busy-waiting with IRQs disabled; assumes early UART base is valid and clocked; no timeout.

Study notes: newline translation to CRLF is handled manually.
