# Research: sources/bpf-next/drivers/ufs/core/ufs-txeq.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-txeq.c`
- Purpose: adaptive TX equalization training/retraining for high-speed UFS gears, including preset filtering, FOM evaluation, adapt-length calculation, parameter caching, and application to host/device lanes.
- Important symbols: module params `use_adaptive_txeq`, `adaptive_txeq_gear`, `use_txeq_presets`, `txeq_presets_selected[]`; `ufshcd_config_tx_eq_settings()` is the public entrypoint; `ufshcd_tx_eqtr()` / `__ufshcd_tx_eqtr()` run the training loop; `ufshcd_apply_tx_eq_settings()` writes chosen settings; `ufshcd_retrain_tx_eq()` performs explicit retraining.
- Dependencies: UIC/DME get/set APIs, variant ops hooks (`get_rx_fom`, `apply_tx_eqtr_settings`, `tx_eqtr_notify`, `negotiate_pwr_mode`), HBA cached power info, TXEQ capability fields, and debugfs consumers that read `hba->tx_eq_params`.
- Integration role: implements the algorithmic side of TXEQ for UFSHCI v5-era hardware. It is invoked before/around power-mode changes and can be retriggered by debugfs.
- Risks: feature is opt-in via module params; only HS-G4+ is trained, with more complex PAM-4 handling for HS-G6; correctness depends on many cached per-gear structures and vendor ops; failures during prepare/notify/training can leave power mode temporarily changed until unprepare restores old state.
