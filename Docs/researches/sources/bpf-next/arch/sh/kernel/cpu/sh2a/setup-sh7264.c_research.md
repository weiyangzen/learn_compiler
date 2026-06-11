# Research: sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7264.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh2a/setup-sh7264.c`
- SH7264 SoC description with a much larger interrupt map: 8 grouped SCIF instances, DMAC0-15, RTC, USB host, CMT, MTU2, and others. `groups[]` collapses per-port SCIF subinterrupts into priority groups, while each `scifN_resources[]` exposes four IRQ lines in driver-expected order.
- Integrates `sh-sci`, `sh-cmt-16`, `sh-mtu2`, `sh-rtc`, and `r8a66597_hcd`. `usb_port_power()` writes a fixed register value to `0xffffc0c2`; this is a boardless SoC-side power hook, so portability and sequencing are the main study risks.
