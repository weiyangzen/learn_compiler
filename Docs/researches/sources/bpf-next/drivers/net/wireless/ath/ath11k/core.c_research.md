# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/core.c

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/core.c`
- Purpose: Driver-wide orchestration: hardware parameter table, firmware/board-file selection, SOC/PDEV lifecycle, suspend/resume policy, recovery/reset flows, and common allocation/start/stop helpers.
- Important symbols/config: `ath11k_hw_params[]` is the central per-chip configuration table; `ath11k_pm_quirk_table` and `ath11k_core_pm_notify()` pick runtime PM policy; `ath11k_core_qmi_firmware_ready()` is the main post-QMI bring-up path; `ath11k_core_start()/stop()`, `ath11k_core_pdev_create()/destroy()`, and reset workers (`ath11k_core_restart`, `ath11k_core_reset`) define lifecycle boundaries; board/regdb fetch logic is in `ath11k_core_fetch_*`.
- Dependencies: Nearly every subsystem: QMI, HIF, HTC, WMI, DP, CE, mac80211, debugfs, thermal, spectral, CFR, coredump, DMI/DT/firmware loader, remoteproc-aware power-up via HIF ops.
- Integration role: This is the center of the driver. Bus-specific code allocates `ath11k_base` and sets HIF ops; core then selects hardware params, boots firmware, constructs radios, handles crash recovery, and coordinates suspend/resume and board data loading.
- Risks: `ath11k_hw_params[]` is effectively a hardware contract table; wrong flags ripple into CE layout, interrupt model, firmware memory handling, and optional features. Recovery/reset code is highly concurrent and completion-heavy; failures can wedge the device or suppress future resets via fail counters. Board-data fallback logic is intricate and easy to misread.
- Study notes: Start with `ath11k_core_alloc()` and `ath11k_core_qmi_firmware_ready()`. For hardware understanding, compare the `ath11k_hw_params[]` entries for IPQ8074, WCN6750, and IPQ5018; that explains many later transport branches.
