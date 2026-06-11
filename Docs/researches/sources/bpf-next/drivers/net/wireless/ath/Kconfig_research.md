# Research: sources/bpf-next/drivers/net/wireless/ath/Kconfig

Source group: `group-002720-f1828efbb471`
Grouped report: `Docs/researches/groups/group-002720-f1828efbb471_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/Kconfig`
- Purpose: top-level Kconfig menu for Atheros/Qualcomm wireless drivers under `drivers/net/wireless/ath`.
- Important symbols/config: `WLAN_VENDOR_ATH` gates the subtree; `ATH_COMMON` builds shared ath code; `ATH_DEBUG` and `ATH_TRACEPOINTS` enable debug/tracing hooks; two regulatory-testing toggles (`ATH_REG_DYNAMIC_USER_REG_HINTS`, `ATH_REG_DYNAMIC_USER_CERT_TESTING`) default to `n` and require `CFG80211_CERTIFICATION_ONUS`.
- Dependencies/integration: sources child Kconfig files for ath5k, ath9k, carl9170, ath6kl, ar5523, wil6210, ath10k, wcn36xx, ath11k, and ath12k. This file is the configuration entry point for all later Makefile object selection.
- Risks/study notes: the regulatory options are intentionally hard to enable and the help text warns against general use. Study this together with `ath/Makefile` to map symbols to built objects.
