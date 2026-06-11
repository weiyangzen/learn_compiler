# Research: sources/bpf-next/arch/arm/include/debug/samsung.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/samsung.S`
Purpose: Shared Samsung UART debug macro implementation. Important symbols/config: FIFO helpers for S5PV210 and S3C2440, overridable `fifo_level`/`fifo_full`, `senduart`, and FIFO/non-FIFO polling paths in `busyuart`/`waituarttxrdy`. Dependencies/integration: included by SoC wrappers such as `s3c24xx.S` and `s5pv210.S`. Risks/study: wrapper files can override helper macro names, so behavior is partly late-bound at preprocess time.
