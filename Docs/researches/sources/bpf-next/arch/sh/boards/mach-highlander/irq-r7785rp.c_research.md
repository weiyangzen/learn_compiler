# Research: sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7785rp.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/irq-r7785rp.c`
Purpose: interrupt-controller description for R7785RP, including extra external-bus IRQ lines and FPGA priority programming. Important symbols: two mask registers (`IRLMCR1/2`), `irl2irq[]`, and `highlander_plat_irq_setup()` which additionally clears `PA_IRLSSR1` and programs `PA_IRLPRA`..`PA_IRLPRF`. Dependencies/integration: used by common Highlander IRQ init. Risks/study: unlike other variants this file actively programs FPGA interrupt priorities, so it is both detection and policy.
