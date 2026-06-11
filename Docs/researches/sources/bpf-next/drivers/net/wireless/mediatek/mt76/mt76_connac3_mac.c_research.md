# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.c

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.c`
- Purpose: implements Connac3 HE/EHT radiotap decoding helpers from RX vector words into mac80211 `skb` metadata.
- Important symbols: `mt76_connac3_mac_decode_he_radiotap_ru()` maps RU allocation codes to `NL80211_RATE_INFO_HE_RU_ALLOC_*`; `mt76_connac3_mac_decode_he_mu_radiotap()` appends HE-MU radiotap blocks; `mt76_connac3_mac_decode_eht_radiotap()` builds TLV-style EHT and EHT-USIG radiotap data.
- Dependencies: relies on bit definitions from `mt76_connac3_mac.h`, `mt76_connac.h`, and kernel radiotap structs/constants.
- Integration role: exported helpers for newer connac3 devices, included here because the repository subset shares common mt76 code beside MT7615.
- Risks: radiotap encoding is detail-heavy; incorrect RU, NSS, GI, or beamforming mapping yields misleading sniffed metadata rather than immediate driver failure.
- Study notes: notable comment documents intentional zero-based NSS for interoperability with iwlwifi/Wireshark expectations.
