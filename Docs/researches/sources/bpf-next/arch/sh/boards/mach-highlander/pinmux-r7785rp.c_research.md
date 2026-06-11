# Research: sources/bpf-next/arch/sh/boards/mach-highlander/pinmux-r7785rp.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/pinmux-r7785rp.c`
Purpose: minimal pinmux setup for R7785RP SCIF0 pins. Important symbols: `highlander_plat_pinmux_setup()` requests `GPIO_FN_SCIF0_*`. Dependencies/integration: invoked unconditionally from common `highlander_setup()`, but only built for `CONFIG_SH_R7785RP`. Risks/study: very small, but the common callsite means the build system must ensure a matching implementation is present.
