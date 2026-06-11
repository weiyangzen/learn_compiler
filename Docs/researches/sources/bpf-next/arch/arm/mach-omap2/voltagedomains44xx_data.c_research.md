# Research: sources/bpf-next/arch/arm/mach-omap2/voltagedomains44xx_data.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains44xx_data.c`
Purpose: OMAP4 voltage-domain definitions for `mpu`, `iva`, `core`, and `wakeup`. It supplies VFSM offsets for retention/off timing registers, OPP-table selection for 443x/446x, and attaches OMAP4 VP/VC parameter blocks before registration. Integration role: concrete per-domain objects consumed by `voltage.c`, `vc.c`, and `vp.c`. Risks/study: only 443x/446x OPP data is selected here; unsupported revisions would need external handling.
