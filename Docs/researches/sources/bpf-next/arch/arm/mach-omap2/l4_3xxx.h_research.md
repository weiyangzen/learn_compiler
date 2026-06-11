# Research: sources/bpf-next/arch/arm/mach-omap2/l4_3xxx.h

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/l4_3xxx.h`
- Purpose: OMAP3 L4 firewall region/group IDs for I2C and DSS.
- Important symbols: I2C1/2/3 region IDs, `OMAP3_L4_CORE_FW_DSS_PROT_GROUP`, multiple DSS region constants including ES1/core split.
- Integration role: used where firewall access configuration must target exact L4 regions.
- Risks/study notes: some names alias the same numeric region (`DSS_CORE_REGION` and `DSS_DISPC_REGION` both 4 on non-ES1), so consumers need hardware context.
