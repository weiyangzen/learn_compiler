# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/Kconfig

Source group: `group-002728-4d038dc4c265`
Grouped report: `Docs/researches/groups/group-002728-4d038dc4c265_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/Kconfig`
- Purpose: kernel configuration entry points for ath11k core, bus backends, and optional debug/feature modules.
- Important configuration:
  - `ATH11K`: root tristate for Qualcomm 802.11ax support; depends on `MAC80211 && HAS_DMA`, selects `ATH_COMMON` and `QCOM_QMI_HELPERS`.
  - Bus variants:
    - `ATH11K_AHB`: depends on `ATH11K` and `REMOTEPROC`.
    - `ATH11K_PCI`: depends on `ATH11K && PCI`, selects `MHI_BUS`, `QRTR`, `QRTR_MHI`, and `PCI_PWRCTRL_PWRSEQ` when available.
  - Optional features:
    - `ATH11K_DEBUG`, `ATH11K_DEBUGFS`, `ATH11K_TRACING`
    - `ATH11K_SPECTRAL` and `ATH11K_CFR`, both gated through `ATH11K_DEBUGFS` and `RELAY`.
- Dependencies/integration:
  - This file controls which compilation units in the Makefile become reachable.
  - `ATH11K_PCI` explicitly ties the driver to Qualcomm/MHI control-path infrastructure.
  - `ATH11K_DEBUGFS` is the feature gate for several user-visible diagnostics.
- Risks:
  - Feature visibility is layered: enabling spectral/CFR requires debugfs first, which can be easy to miss in minimal configs.
  - Bus support is split, so build/test matrices need to cover AHB and PCI separately.
- Study notes:
  - Read this together with the Makefile: Kconfig expresses user-facing policy; Makefile shows exact object inclusion.
