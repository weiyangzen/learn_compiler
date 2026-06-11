# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ieee80211.c

Source group: `group-003343-b5f0e1985042`
Grouped report: `Docs/researches/groups/group-003343-b5f0e1985042_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ieee80211.c`
Purpose: 802.11 IE/rate/security parsing and generation helpers. This file is the driver’s generic toolkit for supported rates, WPA/RSN/WPS/WAPI IE lookup, management IE parsing, beacon capability extraction, and basic action-frame parsing.

- Important symbols/configuration: global WPA/RSN OUI/cipher constants define parser matching tables. `rtw_set_ie()`, `rtw_get_ie()`, and `rtw_get_ie_ex()` are foundational IE helpers. `rtw_ieee802_11_parse_elems()` populates `struct rtw_ieee802_11_elems` from a raw IE stream, delegating vendor-specific parsing to `rtw_ieee802_11_parse_vendor_specific()`. `rtw_generate_ie()` synthesizes an IBSS-style beacon/probe IE set from `registry_priv`. `rtw_get_bcn_info()` derives encryption protocol and HT properties from beacon IEs.
- Dependencies: Linux WLAN definitions/macros (`WLAN_EID_*`, `IEEE80211_*`), unaligned access helpers, device tree MAC helpers, and driver structs like `wlan_network`, `registry_priv`, and `bcn_info`.
- Integration role: consumed by MLME join selection and connection setup. Security parsing feeds cipher/auth detection; IE generation feeds ad-hoc/AP setup; HT parsing feeds rate/protection setup.
- Risks: many parsers rely on fixed management-frame layout offsets such as `12` or `_FIXED_IE_LENGTH_`; malformed inputs can still stress assumptions if caller-provided lengths are wrong. Some scanning loops use `while (cnt < in_len)` instead of stricter `cnt + 2 <= in_len`, so caller validation matters. `rtw_get_wpa_ie()` returns `*wpa_ie_len = *(pbuf + 1)` but some callers pass `wpa_ielen + 2` into parsers, so length conventions are easy to misuse.
- Study notes: the file has three layers: raw IE cursor utilities, security-specific extractors/parsers, and higher-level beacon/management helpers. When following association setup, connect this file with `rtw_restruct_sec_ie()` and `rtw_restructure_ht_ie()` in `rtw_mlme.c`.
