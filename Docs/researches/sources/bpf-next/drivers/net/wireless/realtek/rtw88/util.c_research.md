# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/util.c

Source group: `group-002888-9f1f16b515c0`
Grouped report: `Docs/researches/groups/group-002888-9f1f16b515c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/util.c`
- Purpose: assorted common helpers for hardware polling, LTE coexistence register access, register restore, rate decoding, and safe iteration over stations/vifs.
- Important symbols: `check_hw_ready()`, `ltecoex_read_reg()`, `ltecoex_reg_write()`, `rtw_restore_reg()`, `rtw_desc_to_mcsrate()`, `rtw_iterate_stas()`, and `rtw_iterate_vifs()`.
- Dependencies: chip LTE coexistence address tables, generic register I/O, mac80211 atomic iteration APIs, and device mutex ownership for the non-atomic collector-based iterators.
- Integration role: utility layer used broadly by coexistence, PHY, WOW, and other management code.
- Risks: `rtw_desc_to_mcsrate()` leaves `nss=0` for legacy HT MCS ranges instead of deriving stream count from MCS index; callers must interpret that convention correctly.
- Study notes: the two-stage vif/sta iterators exist to avoid holding atomic iteration context while executing arbitrary callbacks.
