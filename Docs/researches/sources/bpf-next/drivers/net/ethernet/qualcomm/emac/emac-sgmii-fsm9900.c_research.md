# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii-fsm9900.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/emac/emac-sgmii-fsm9900.c`
Purpose: FSM9900-specific SGMII/SerDes bring-up routine for Qualcomm EMAC. Important symbols are the large register-offset/bitfield tables, `struct emac_reg_write`, `emac_reg_write_all()`, and the staged init arrays (`physical_coding_sublayer_programming`, `sysclk_refclk_setting`, `pll_setting`, `cdr_setting`, `tx_rx_setting`). Dependencies are MMIO helpers plus `struct emac_adapter`/`struct emac_sgmii` from `emac.h`; integration is via `emac_sgmii_init_fsm9900()` called through `sgmii_ops`. Risks/study notes: this is hard-coded analog tuning data with no runtime capability checks; startup success depends on polling `EMAC_QSERDES_COM_RESET_SM` for `READY`, and timeout handling is only `-EIO` plus log.
