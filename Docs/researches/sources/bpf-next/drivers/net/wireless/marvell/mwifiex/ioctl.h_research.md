# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ioctl.h

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ioctl.h`
- Purpose: internal driver-facing configuration/data structures for scans, security, power management, BA/reorder debug, register/eeprom access, vendor IEs, MEF/coalescing, and TDLS operations.
- Important symbols/configuration: band bits (`BAND_B/G/A/GN/AN/AAC`), scan types, multicast modes, `struct mwifiex_uap_bss_param`, `struct mwifiex_ds_encrypt_key`, power-save structs, `MWIFIEX_IE_HDR_SIZE`, VSIE masks, coalescing limits, and TDLS operation structs.
- Dependencies: references kernel networking/WLAN types (`cfg80211_ssid`, `station_parameters`, `ieee80211_ht_cap`, `ieee80211_vht_cap`) and shares constants with `fw.h`/`main.h` such as `NUM_WEP_KEYS`, `IEEE_MAX_IE_SIZE`, and rate/channel limits.
- Integration role: forms the in-memory API between cfg80211/ioctl-like control paths and command builders. For example, UAP config, scan config, encryption key settings, and debug dumps are shaped here before being translated into firmware TLVs/commands elsewhere.
- Risks/study notes: despite the filename, this is not a userspace UAPI header; many structures contain raw pointers (`ssid_list`, `params`, `ext_capab`, `supp_rates`, `ht_capab`, `mef_entry`) and therefore are host-only representations. Watch for semantic overlap with firmware structs in `fw.h`: similarly named types can be host-side vs wire-side versions.
