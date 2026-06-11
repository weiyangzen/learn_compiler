# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.c`
- Purpose: board-level antenna selection support, including capability detection from SPROM, translation between driver antenna configs and ucode bit patterns, and SHM programming of default TX/RX antenna settings.
- Important symbols/config: `brcms_c_antsel_attach()` detects `ANTSEL_2x3`/`ANTSEL_2x4` from SPROM and board flags; `brcms_c_antsel_init_cfg()` seeds default configs; `brcms_c_antsel_cfgupd()` writes `M_MIMO_ANTSEL_TXDFLT` and `M_MIMO_ANTSEL_RXDFLT`; conversion helpers map config IDs to/from ucode patterns.
- Dependencies/integration: depends on `antsel_info`/`brcms_antselcfg` types from unseen headers, SPROM contents via BCMA/SSB structures, and SHM write helpers in the low MAC layer.
- Risks: capability detection relies on board metadata and includes special-case hacks; lookup tables encode opaque GPIO/ucode patterns, so wrong table selection would mis-steer antennas.
- Study notes: understand three representations: stored config bytes, “antsel id”, and ucode-facing `mimo_antsel` pattern.
