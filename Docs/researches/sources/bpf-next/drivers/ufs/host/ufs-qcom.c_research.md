# Research: sources/bpf-next/drivers/ufs/host/ufs-qcom.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-qcom.c`
- Purpose: Qualcomm UFS variant driver layered on `ufshcd`/`ufshcd-pltfrm`, covering bring-up, PHY/reset/clock sequencing, power-mode negotiation, ICC bandwidth voting, optional inline crypto (ICE), debug/testbus, MCQ/ESI, and some HS-G6 equalization/EOM support.
- Important symbols/config: `ufs_hba_qcom_vops` and `ufs_hba_qcom_sa8255p_vops` are the integration points; `ufs_qcom_bw_table` drives interconnect votes by mode/gear/lane; `ufs_qcom_dev_fixups[]` maps vendor quirks; `ufs_qcom_set_caps()`, `ufs_qcom_advertise_quirks()`, and `ufs_qcom_set_host_params()` shape host behavior.
- Dependencies: heavy use of core UFS helpers (`ufshcd_*`, DME get/set, power mode change, MCQ helpers), Linux PHY/clk/reset/gpio/interconnect/runtime PM APIs, and Qualcomm ICE (`qcom_ice_*`) under `CONFIG_SCSI_UFS_CRYPTO`.
- Integration role: `ufs_qcom_probe()` picks variant ops from OF match data and hands control to `ufshcd_pltfrm_init()`. Runtime callbacks manage link startup, HCE enable, suspend/resume, clock scaling, device reset, debug dumps, MCQ resource mapping, and ESI IRQ setup.
- Risks: many paths are HW-version-specific and timing-sensitive; suspend/resume and clock-scaling paths assume correct Hibern8 transitions; `ufs_qcom_config_esi()` allocates MSI IRQs and manually unwinds on partial failure; PHY gear/REINIT logic can silently change negotiated behavior; bandwidth tables clamp out-of-range gear/lane values.
- Study notes: focus on `ufs_qcom_init()`, `ufs_qcom_power_up_sequence()`, `ufs_qcom_pwr_change_notify()`, `ufs_qcom_clk_scale_notify()`, `ufs_qcom_fixup_tx_adapt_l0l1l2l3()`, and MCQ/ESI helpers to understand lifecycle and vendor-specific extensions.
