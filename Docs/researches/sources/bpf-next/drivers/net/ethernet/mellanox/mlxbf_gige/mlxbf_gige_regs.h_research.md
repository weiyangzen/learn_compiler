# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_regs.h

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxbf_gige/mlxbf_gige_regs.h`
Purpose: shared MMIO register map and bit definitions for BlueField GigE, LLU, and PLU blocks. Important symbols: control/status/IRQ offsets, RX/TX queue registers, MAC filter registers, BF2/BF3 pause counter offsets, SGMII/IPG constants, `MLXBF_GIGE_MMIO_REG_SZ`. Dependencies/integration: consumed everywhere in the driver; effectively the software-visible device ABI. Risks/study notes: several macros depend on a local `priv` symbol (`MLXBF_GIGE_TX_PAUSE_CNT_*`), so they are convenience macros rather than generic constants.
