# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ht.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ht.h`
- Purpose/role: HT capability/state definitions used per station/BSS. `struct ht_priv` tracks AMPDU/AMSDU, SGI, coexistence, LDPC/STBC/beamforming capabilities, and cached `ieee80211_ht_cap`; helper macros extract/set HT capability bits.
- Risks/study: this header is state-centric rather than algorithmic, so correctness depends on consistent updates from association and beacon parsing. Study with `wifi.h` HT element structs and MLME-EXT handlers when changing bit semantics.
