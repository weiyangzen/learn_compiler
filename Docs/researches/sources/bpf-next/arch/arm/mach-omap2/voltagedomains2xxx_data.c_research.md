# Research: sources/bpf-next/arch/arm/mach-omap2/voltagedomains2xxx_data.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains2xxx_data.c`
Purpose: minimal OMAP2 voltage-domain registration data. It defines only non-scalable `core` and `wakeup` domains and registers them in `omap2xxx_voltagedomains_init()`. Integration role: provides names for lookup without VC/VP machinery. Risk/study: intentionally sparse; no scaling metadata means generic late-init will skip them.
