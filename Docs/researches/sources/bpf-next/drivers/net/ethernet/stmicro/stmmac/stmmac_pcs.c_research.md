# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.c`
- Purpose: integrated PCS implementation for phylink-managed SGMII/BASE-X link handling on stmmac hardware.
- Important symbols: `dwmac_integrated_pcs_ops` implements `pcs_inband_caps`, enable/disable, state readout, config, and AN restart; `stmmac_integrated_pcs_init()` allocates and wires `struct stmmac_pcs`.
- Link-state logic: BASE-X uses standard Clause 22-style advertisement/LPA decoding via `phylink_mii_c22_pcs_decode_state()`. Non-802.3z mode reads vendor RGSMII status bits for link, duplex, and 10/100/1000 speed.
- Dependencies: phylink PCS framework, MMIO register access, `dwmac_ctrl_ane()` from the header, and driver fields like `priv->hw->reverse_sgmii_enable` and `STMMAC_FLAG_SERDES_SUPPORTS_2500M`.
- Integration role: IRQ handler `stmmac_integrated_pcs_irq()` updates extra stats, logs AN/link events, and notifies phylink via `phylink_pcs_change()`. `get_phy_intf_sel()` maps phylink interface choice to MAC selector values.
- Risks: support for TBI/RTBI is inferred from `BMSR_ESTATEN`, so hardware advertising inconsistent extended-status behavior could misclassify capabilities. Non-802.3z state decoding depends on board-supplied `rgsmii_status_mask` and offsets being correct.
