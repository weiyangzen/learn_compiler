# Research: sources/bpf-next/arch/sh/boards/mach-se/7343/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7343/setup.c`
Purpose: SE7343 platform-device inventory for heartbeat, NOR flash, dual 8250 UARTs, and ISP116x USB host, with late binding of IRQ numbers from the FPGA IRQ domain. Important symbols: flash partitions, `serial_platform_data[]`, USB resource array with an IRQ filled in later, and `sh7343se_setup()` which programs FPGA/port mux registers. Dependencies/integration: depends on `se7343_irq_domain` exported from `irq.c`. Risks/study: dynamic IRQ mapping is the key integration point; device setup order assumes the IRQ domain is ready first.
