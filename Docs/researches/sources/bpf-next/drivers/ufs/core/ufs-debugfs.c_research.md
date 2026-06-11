# Research: sources/bpf-next/drivers/ufs/core/ufs-debugfs.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs-debugfs.c`
- Purpose: creates per-HBA debugfs controls and reports for UFS stats, exception-event masking, saved error injection, and TX equalization introspection/retraining.
- Important symbols: global root `ufs_debugfs_root`; `ufs_debugfs_hba_init()/exit()`; `ufs_debugfs_exception_event()` rate-limits EE handling; `ufs_saved_err_write()` mutates `hba->saved_err` / `saved_uic_err` and schedules EH; TXEQ handlers expose `host_tx_eq_params`, `device_tx_eq_params`, EQTR records, and `tx_eq_ctrl`.
- Dependencies: debugfs, `seq_file`, workqueues, runtime PM via `ufshcd_rpm_get_sync()`, `host_sem`, `ee_ctrl_mutex`, TXEQ helpers from `ufshcd-priv.h`, and HBA fields like `ufs_stats`, `tx_eq_params`, capability bits, and exception-event masks.
- Integration role: debug/operator surface layered on top of core state. It both observes (`stats`, FOM matrices) and perturbs runtime (`saved_err`, `exception_event_mask`, `tx_eq_ctrl retrain`).
- Risks: some handlers discriminate behavior by debugfs file name string comparisons; write paths can trigger error handling or hardware retraining; access serialization relies on helper pair `ufs_debugfs_get_user_access()` / `put_user_access()` and correct `host_sem` usage; gear value is smuggled via `i_private` casts.
