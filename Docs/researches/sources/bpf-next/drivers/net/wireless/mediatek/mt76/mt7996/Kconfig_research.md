# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/Kconfig

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7996/Kconfig`
Purpose: build-time configuration for MT7996 PCIe support and optional NPU support.

Important symbols/configuration: `MT7996E` selects `MT76_CONNAC_LIB`, `WANT_DEV_COREDUMP`, and `RELAY`; depends on `MAC80211` and `PCI`. `MT7996_NPU` is gated on `MT7996E` plus `NET_AIROHA_NPU`.

Dependencies/integration: drives compilation of the mt7996 object list and optional NPU code in the Makefile.

Risks/study notes: `select WANT_DEV_COREDUMP` and `select RELAY` explain why later debugfs/coredump code assumes those subsystems may exist.
