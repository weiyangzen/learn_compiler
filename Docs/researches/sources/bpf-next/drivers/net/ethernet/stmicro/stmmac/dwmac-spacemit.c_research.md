# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-spacemit.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-spacemit.c`
- Purpose: Spacemit K3 glue using an APMU syscon for interface select, wake IRQ enable, and programmable RGMII delay lines; `spacemit_dwmac_detected_delay_value()` converts ps delays into hardware codes with a fixed step/factor.
- Integration/risk: depends on `spacemit,apmu` phandle args carrying control and delay-register offsets, optional `tx-internal-delay-ps` / `rx-internal-delay-ps`, and standard stmmac resources; probe exports `get_interfaces` plus `set_phy_intf_sel`, preprograms delays, and updates wake-IRQ enable based on `wol_irq`. Risks are tight delay-range validation, only wake IRQ bit being managed despite other control bits existing, and no stored/useful TX clock hookup beyond enabling it.
