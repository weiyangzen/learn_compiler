# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-meson8b.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-meson8b.c`
- Purpose: richer Amlogic glue for Meson8b/Meson8m2/GXBB/AXG/G12A; it builds an internal RGMII TX clock tree from register bits, switches RMII/RGMII mode, and programs TX/RX delay paths including optional timing-adjustment clock use.
- Integration/risk: depends on DT PHY mode plus `amlogic,tx-delay-ns`, `rx-internal-delay-ps` or legacy `amlogic,rx-delay-ns`, optional `timing-adjustment` clock, and SoC-specific match data. Risks are strict delay validation, many mode-specific magic fields, and variant-dependent RX delay capabilities; if RX retiming is requested without `timing-adjustment`, probe fails.
