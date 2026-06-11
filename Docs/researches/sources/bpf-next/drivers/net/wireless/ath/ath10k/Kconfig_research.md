# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/Kconfig

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/Kconfig`
- Purpose: configuration matrix for ath10k core plus bus variants and optional features.
- Important symbols/config: `ATH10K` selects `ATH_COMMON`, `CRC32`, `WANT_DEV_COREDUMP`, and `ATH10K_CE`; bus backends are split into `ATH10K_PCI`, `AHB`, `SDIO`, `USB`, and `SNOC`. Optional features include debug, debugfs, LEDs, spectral scan, tracing, and DFS certification mode.
- Dependencies/integration: the config symbols map directly onto object groups in `ath10k/Makefile`, including core, bus-specific frontends, CE transport, and optional tracing/debug/coredump modules.
- Risks/study notes: `ATH10K_USB` is explicitly marked experimental; `ATH10K_AHB` depends on `ATH10K_PCI` because it reuses PCI transport/core logic, which is an important architectural clue before reading `ahb.c`.
