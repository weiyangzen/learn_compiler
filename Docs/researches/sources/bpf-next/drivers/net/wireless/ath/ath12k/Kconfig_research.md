# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/Kconfig

Source group: `group-002737-286b2596407b`
Grouped report: `Docs/researches/groups/group-002737-286b2596407b_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/Kconfig`
- Purpose: build-time feature matrix for ath12k. It defines the base Wi-Fi 7 driver option and optional subfeatures such as AHB bus support, debugging, debugfs, tracing, and coredump.
- Important symbols/config: `ATH12K` is the top-level tristate and depends on `MAC80211 && HAS_DMA && PCI`; `ATH12K_AHB` adds REMOTEPROC-based AHB support; `ATH12K_DEBUG`, `ATH12K_DEBUGFS`, `ATH12K_TRACING`, and `ATH12K_COREDUMP` gate optional diagnostics and crash collection.
- Dependencies/integration: selects Qualcomm transport/platform helpers (`QCOM_QMI_HELPERS`, `MHI_BUS`, `QRTR`, `QRTR_MHI`, optional `PCI_PWRCTRL_PWRSEQ`). These config symbols drive conditional objects in the Makefile such as `ahb.o`, `acpi.o`, `wow.o`, `trace.o`, and `coredump.o`.
- Risks: the base `ATH12K` symbol depends on `PCI`, while `ATH12K_AHB` layers on top of it instead of providing an alternate non-PCI root. That means the module composition is intentionally unified, but the dependency shape is non-obvious if you expect AHB-only builds.
- Study notes: read this together with `ath12k/Makefile`; Kconfig tells you which knobs exist, while the Makefile shows which translation units those knobs pull in.
