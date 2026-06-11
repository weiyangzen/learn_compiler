# Research: sources/bpf-next/drivers/ufs/host/ufshcd-pltfrm.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufshcd-pltfrm.c`
- Purpose: shared platform-bus glue for non-PCI UFS hosts, plus common helpers for clocks, regulators, OPPs, lane count, host params, and power negotiation.
- Important symbols/config: `ufshcd_pltfrm_init()/remove()` are the main entry points; `ufshcd_parse_clock_info()`, `ufshcd_parse_operating_points()`, and `ufshcd_parse_regulator_info()` populate HBA resources; `ufshcd_negotiate_pwr_params()` and `ufshcd_parse_gear_limits()` implement cross-platform policy.
- Dependencies: device tree, runtime PM, OPP framework, clk/regulator APIs, and core UFS host types.
- Integration role: platform variant drivers call `ufshcd_pltfrm_init(pdev, vops)` and then receive callbacks via `vops`; this file bridges DT-described resources into the generic HBA.
- Risks: DT parsing is permissive in some cases and strict in others; `freq-table-hz` and `operating-points-v2` are mutually exclusive; OPP clock indexing assumes `clock-names` order lines up with indexed OPP frequencies.
- Study notes: this file explains how vendor drivers get clocks/regulators and how host/device power capabilities are reconciled.
