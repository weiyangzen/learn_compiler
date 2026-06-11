# Research: sources/bpf-next/drivers/phy/samsung/phy-gs101-ufs.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-gs101-ufs.c`
- Purpose: GS101/Tensor-specific UFS PHY tables with custom calibration and hibern8 handling.
- Important symbols/config: `PHY_TRSV_REG_CFG_GS101`, pre-init/pre-HS/post-HS tables, hibern8 tables, `gs101_phy_wait_for_calibration()`, `gs101_phy_wait_for_cdr_lock()`, exported `tensor_gs101_ufs_phy`.
- Dependencies: `phy-samsung-ufs.h` and shared frontend logic.
- Integration role: extends the common UFS state machine with both calibration wait logic and hibern8 enter/exit reprogramming specific to GS101 PMA layout.
- Risks: `tensor_gs101_pre_pwr_hs_config[]` as shown has no `END_UFS_PHY_CFG` terminator, which is notable because the shared code iterates until `cfg->id == 0`; if this is not truncated in the prompt, it is a high-risk table-walk bug.
- Study notes: lock recovery explicitly toggles RX CDR override bits per lane, similar in spirit to the AutoV920 backend but with different status bits.
