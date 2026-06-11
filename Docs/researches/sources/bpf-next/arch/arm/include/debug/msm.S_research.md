# Research: sources/bpf-next/arch/arm/include/debug/msm.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/debug/msm.S`
Purpose: Qualcomm MSM UARTDM early debug implementation. Important symbols/config: `CONFIG_DEBUG_UART_PHYS/VIRT`, write to `UARTDM_TF` at `0x70`, readiness handling through status/interrupt registers, explicit TX-ready clearing and NCF update. Dependencies/integration: plugs into generic debug code; uses `ARM_BE8(rev ...)` for endian-safe register accesses. Risks/study: sequencing is more stateful than simple 8250-style UARTs, so register layout mismatches would silently hang early printk.
