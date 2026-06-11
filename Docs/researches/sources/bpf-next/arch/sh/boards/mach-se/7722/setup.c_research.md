# Research: sources/bpf-next/arch/sh/boards/mach-se/7722/setup.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7722/setup.c`
Purpose: SE7722 device inventory for heartbeat, Ethernet, CF IDE, and keypad, plus port/pin initialization. Important symbols: platform devices with IRQs filled dynamically from `se7722_irq_domain`, `sh_keysc_info` defining a 30-key matrix, and `se7722_setup()` which programs many port-selection/HIZ registers for FPGA, LCDC, SIOF1, and KEYSC. Dependencies/integration: depends on `mrshpc_setup_windows()` and the IRQ domain from `irq.c`. Risks/study: multiple subsystems are pinmux-coupled here; keypad and LCDC especially depend on matching port-selection writes.
