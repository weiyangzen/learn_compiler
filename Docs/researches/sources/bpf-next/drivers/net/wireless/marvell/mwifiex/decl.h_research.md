# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/decl.h

Source group: `group-002827-05e49c8a4f3f`
Grouped report: `Docs/researches/groups/group-002827-05e49c8a4f3f_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/decl.h`
- Purpose: shared internal declarations for the driver subset; defines constants, enums, packed protocol-facing structs, and common small helper data structures.
- Important symbols/config:
  - Core limits/sizes: `MWIFIEX_MAX_BSS_NUM`, `MWIFIEX_MIN_DATA_HEADER_LEN`, management/auth header length macros, rate index constants, RX/TX buffer limits.
  - State bits/enums: `mwifiex_bss_type`, `mwifiex_bss_role`, `mwifiex_tdls_status`, `mwifiex_data_frame_type`, `mwifiex_chan_width`, `mwifiex_chan_offset`.
  - Common structs: `mwifiex_wait_queue`, `mwifiex_rxinfo`, `mwifiex_txinfo`, `mwifiex_chan_stats`, `mwifiex_histogram_data`, `mwifiex_iface_comb`, `mwifiex_radar_params`, `mwifiex_11h_intf_state`.
- Dependencies: includes Linux wait/timer/802.11/cfg80211 headers and is consumed broadly by the other files in this subset.
- Integration role:
  - Acts as the internal ABI contract between cfg80211 logic, firmware command/event code, debugfs, and rate/channel utilities.
  - Header-size macros here directly shape skb layout in `cfg80211.c` and command/data framing elsewhere.
- Risks:
  - Packed structs and header-size macros must stay consistent with firmware expectations; silent breakage is possible if changed casually.
  - Several constants are protocol-semantic, not just local tuning values.
- Study notes:
  - This is the best map for decoding field names and magic constants seen elsewhere.
  - `HOST_MLME_*`, `MWIFIEX_MGMT_*`, TDLS, and radar-related definitions are especially relevant to `cfg80211.c`.
