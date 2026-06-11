# Research: sources/bpf-next/net/wireless/util.c

Source group: `group-004157-893af851014e`
Grouped report: `Docs/researches/groups/group-004157-893af851014e_research.md`

## `sources/bpf-next/net/wireless/util.c`

- Purpose: shared cfg80211/802.11 utility implementation covering rate selection, frequency/channel conversion, key validation, 802.11-to-802.3 header conversion, A-MSDU parsing/decapsulation, QoS classification, interface-combination checks, bitrate computation, and radio/channel capability helpers.
- Important symbols/configuration: exported helpers such as `ieee80211_get_response_rate`, `ieee80211_channel_to_freq_khz`, `ieee80211_get_channel_khz`, `cfg80211_validate_key_settings`, `ieee80211_data_to_8023_exthdr`, `ieee80211_amsdu_to_8023s`, `cfg80211_classify8021d`, `cfg80211_change_iface`, `cfg80211_calculate_bitrate`, `cfg80211_iter_combinations`, `cfg80211_iftype_allowed`, `cfg80211_remove_link`, and `cfg80211_radio_chandef_valid`. It also exports the LLC/SNAP constants `rfc1042_header` and `bridge_tunnel_header`.
- Dependencies: core kernel networking headers plus `net/cfg80211.h`, `net/ip.h`, `net/dsfield.h`, VLAN/MPLS helpers, `linux/gcd.h`, `linux/bitfield.h`, `linux/nospec.h`, and local `core.h`/`rdev-ops.h`. Many functions are `EXPORT_SYMBOL`, so this file is part of the internal wireless subsystem API surface.
- Integration role: this is glue code shared by cfg80211 core and drivers. It centralizes spec math and validation so drivers can delegate common behavior instead of reimplementing 802.11 parsing, rate math, or interface-combination rules.
- Risks: several paths encode dense standards logic as literal tables and magic constants, especially bitrate calculators for HT/VHT/HE/EHT/UHR/S1G and operating-class mapping. Those tables are correctness-critical and vulnerable to spec drift or off-by-one mistakes when new PHY modes appear.
- Risks: frame-conversion and A-MSDU routines are security-sensitive. `ieee80211_amsdu_to_8023s()` and `is_amsdu_aggregation_attack()` explicitly defend against aggregation injection, but the code still depends on careful bounds handling, mesh-header interpretation, and selective skb/frag reuse.
- Risks: policy helpers sometimes intentionally return permissive results. `cfg80211_validate_key_settings()` allows unknown ciphers if the driver advertises them, and many bitrate helpers warn then return `0`, which can hide upstream misuse unless callers treat zero as invalid.
- Study notes: units vary by API. Frequency helpers operate in kHz internally; many driver-facing channel APIs still use MHz. `cfg80211_calculate_bitrate()` returns units of 100 kbps, matching nl80211/station-info conventions rather than raw bps.
- Study notes: multi-link and multi-radio handling is partial and explicit. Some functions skip MLO (`valid_links`) or restrict per-radio calculations (`cfg80211_calculate_bi_data`, `cfg80211_wdev_channel_allowed`), so reading callers requires paying attention to single-link assumptions.
