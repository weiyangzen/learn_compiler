# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/Kconfig

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/Kconfig`
- Purpose: Kconfig menu for the newer `rtw89` 802.11ax/11be driver family.
- Important symbols/configuration: top-level `RTW89`; transport configs `RTW89_PCI` and `RTW89_USB`; chip configs for 8851/8852/8922 variants; debug toggles `RTW89_DEBUGMSG` and `RTW89_DEBUGFS`; `RTW89_CORE` selects `WANT_DEV_COREDUMP`.
- Dependencies: `MAC80211` globally, plus `PCI`, `USB`, and `CFG80211_DEBUGFS` where relevant.
- Integration role: controls which objects from the accompanying `Makefile` are built and which transport/chip modules are exposed to users.
- Risks/study notes: many device configs are plain tristates with hidden companion symbols; build correctness depends on the `select` relationships here matching the object graph in `Makefile`.
