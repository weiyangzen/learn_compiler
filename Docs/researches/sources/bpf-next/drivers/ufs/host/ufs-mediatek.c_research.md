# Research: sources/bpf-next/drivers/ufs/host/ufs-mediatek.c

Source group: `group-003395-2cd3d8dfa68f`
Grouped report: `Docs/researches/groups/group-003395-2cd3d8dfa68f_research.md`

## `sources/bpf-next/drivers/ufs/host/ufs-mediatek.c`
- Purpose: full MediaTek UFS platform driver implementing secure-monitor-assisted power control, PHY/reset handling, clock scaling, regulator quirks, MCQ, event tracing, and PM integration.
- Important symbols/configuration: core init path is `ufs_mtk_init()`, which sets caps/quirks, binds PHY, resets hardware, enables crypto/WB/clock scaling, initializes clocks and MCQ IRQs, and powers the MPHY. Operational hooks include `ufs_mtk_setup_clocks()`, `ufs_mtk_hce_enable_notify()`, `ufs_mtk_link_startup_notify()`, `ufs_mtk_pwr_change_notify()`, `ufs_mtk_suspend/resume()`, `ufs_mtk_fixup_dev_quirks()`, and MCQ helpers like `ufs_mtk_config_mcq()`.
- Dependencies: pulls in Secure Monitor wrappers from `ufs-mediatek-sip.h`, tracepoints from `ufs-mediatek-trace.h`, optional PHY/reset/regulator resources, DT boolean feature flags, block layer MCQ plumbing, and many ufshcd core services.
- Integration role: this is the main MTK hardware adaptation layer, not just a thin glue driver. It mediates reference clock handshakes, host/device resets, UniPro LPM/HPM transitions, vreg policy, PM QoS/clock mux scaling, device-specific quirks, and MCQ interrupt wiring.
- Risks: many platform behaviors are driven by optional DT booleans, so missing properties degrade features silently; suspend/resume returns success in some recovery paths to avoid I/O hangs, which can mask underlying faults; MCQ setup assumes up to 8 IRQs and mixes legacy/non-legacy IP version behavior; several helper paths log and continue instead of failing hard.
- Study notes: this file is dense but structured around `ufs_hba_variant_ops`; reading it alongside `ufs-mediatek.h` is necessary because many registers/states/caps are private MTK definitions.
