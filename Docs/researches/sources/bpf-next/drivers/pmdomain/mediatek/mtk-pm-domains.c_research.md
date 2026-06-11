# Research: sources/bpf-next/drivers/pmdomain/mediatek/mtk-pm-domains.c

Source group: `group-003096-a10fa23e869e`
Grouped report: `Docs/researches/groups/group-003096-a10fa23e869e_research.md`

## `sources/bpf-next/drivers/pmdomain/mediatek/mtk-pm-domains.c`
Purpose: current generic Mediatek PM-domain controller implementation supporting both direct MTCMOS control and hardware-voter-controlled domains across many SoCs.

Important symbols/configuration: core structs `scpsys`, `scpsys_domain`; sequencing helpers for SRAM, bus protection, direct-control power (`scpsys_power_on/off`), HW voter (`scpsys_hwv_power_on/off`), RTFF save/restore, modem-specific power sequence, bus-protection regmap lookup, and OF match table tying compat strings to SoC data headers.

Dependencies: `regmap`, `syscon`, generic PM domains, clocks, regulators, `infracfg`, optional SMCCC secure call path (`scpsys_sec_infra_power_on()`), all SoC header tables in this directory.

Integration role: probe builds `genpd_onecell_data` from child nodes, optionally nests subdomains from DT hierarchy, and registers an OF genpd provider. It is the execution engine behind all `mtXXXX-pm-domains.h` data tables.

Risks/study notes: child clock splitting is based on `clock-names` containing `'-'`; names with hyphens are treated as subsystem clocks, which is a convention-heavy parser. Error cleanup powers off and removes domains but cannot unregister the provider once added, so sequencing failures before provider registration matter most. MT8189’s split bus-protection flow and MT8196’s HW-voter path are the key newer control-flow branches to study.
