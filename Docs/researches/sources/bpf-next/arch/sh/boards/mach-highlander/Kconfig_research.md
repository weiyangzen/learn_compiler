# Research: sources/bpf-next/arch/sh/boards/mach-highlander/Kconfig

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-highlander/Kconfig`
Purpose: Kconfig choice for Highlander board variants. Important configuration: mutually exclusive `SH_R7780RP`, `SH_R7780MP`, and `SH_R7785RP`, each gated by CPU subtype; `SH_R7785RP` also selects `GPIOLIB`. Integration role: drives which IRQ/pinmux objects get linked and which machine behavior `setup.c` expects. Risks/study: several source files are variant-specific, so incorrect board selection changes both device inventory and interrupt routing.
