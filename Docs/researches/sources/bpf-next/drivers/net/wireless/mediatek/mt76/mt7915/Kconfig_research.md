# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/Kconfig

Source group: `group-002838-130df36fd793`
Grouped report: `Docs/researches/groups/group-002838-130df36fd793_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/Kconfig`
Purpose: build-time feature selection for MT7915 PCIe and MT798x WMAC support.

Important symbols/configuration: `MT7915E` is a tristate depending on `MAC80211` and `PCI`, selecting `MT76_CONNAC_LIB`, `WANT_DEV_COREDUMP`, and `RELAY`; `MT798X_WMAC` is a bool layered on `MT7915E`, gated by MediaTek arch or `COMPILE_TEST`, and selects `REGMAP`.

Dependencies: kbuild/Kconfig symbols only; no runtime logic here.

Integration role: controls whether the mt7915 driver objects and optional SoC WMAC support are compiled, and whether devcoredump infrastructure is reachable through selected configs.

Risks: `MT798X_WMAC` cannot stand alone; reviewers should note that `WANT_DEV_COREDUMP` and `RELAY` are auto-selected when `MT7915E` is enabled.

Study notes: the help text explicitly distinguishes PCIe MT7915 from integrated MT7981/7986 WMAC reuse.
