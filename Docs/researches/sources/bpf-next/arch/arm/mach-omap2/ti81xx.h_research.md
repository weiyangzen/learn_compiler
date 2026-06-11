# Research: sources/bpf-next/arch/arm/mach-omap2/ti81xx.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/ti81xx.h`
Purpose: central TI81xx base-address constants, including SCM/CTRL/PRCM/interrupt controller and a TAP-base workaround for revision probing. Integration role: feeds shared OMAP code that expects TAP-relative device-ID access. Risks/study: small but ABI-sensitive; the TAP-base adjustment is a compatibility hack worth preserving.
