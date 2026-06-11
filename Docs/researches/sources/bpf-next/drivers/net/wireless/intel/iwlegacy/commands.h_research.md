# Research: sources/bpf-next/drivers/net/wireless/intel/iwlegacy/commands.h

Source group: `group-002799-62e4148167cd`
Grouped report: `Docs/researches/groups/group-002799-62e4148167cd_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/commands.h`
Purpose: protocol/ABI header for `iwlegacy` host<->firmware interaction. It defines command IDs, notification IDs, bitfields, packed wire structs, and layout assumptions for both 3945 and 4965 devices. This is effectively the microcode command surface for RXON, TX, scan, station table, QoS, power, BT coexistence, statistics, calibration, and error reporting.

Important symbols/configuration:
- Command namespace enum: `C_*` host commands and `N_*` firmware notifications such as `C_RXON`, `C_ADD_STA`, `C_SCAN`, `C_TX`, `C_POWER_TBL`, `N_RX`, `N_SCAN_COMPLETE`, `N_COMPRESSED_BA`.
- Sequence helpers: `SEQ_TO_QUEUE`, `SEQ_TO_IDX`, `QUEUE_TO_SEQ`, `SEQ_HUGE_FRAME`, `SEQ_RX_FRAME`; these encode queue/id metadata into `struct il_cmd_header.sequence`.
- Rate/MCS bitfields: `RATE_MCS_*`, antenna masks, HT/CCK/OFDM flags. These govern TX/RX interpretation for `rate_n_flags` across RX results, TX commands, and link quality tables.
- RXON configuration surface: `RXON_FLG_*`, `RXON_FILTER_*`, `struct il_rxon_cmd`, `struct il*_rxon_assoc_cmd`, `struct il_rxon_time_cmd`, channel-switch structs.
- Station/key management: `struct il_addsta_cmd`, `struct il4965_keyinfo`, `STA_FLG_*`, `STA_MODIFY_*`, WEP command structs.
- TX/RX ABI: `struct il_tx_cmd`, `struct il3945_tx_cmd`, `struct il_rx_phy_res`, `struct il4965_tx_resp`, `struct il_rx_pkt`.
- Power/scan/calibration/statistics: `struct il_powertable_cmd`, `struct il_scan_cmd`, `struct il_sensitivity_cmd`, `struct il_calib_diff_gain_cmd`, `struct il_notif_stats`.

Dependencies:
- Pulls in `<linux/ieee80211.h>` for `struct ieee80211_hdr`, `ETH_ALEN`, frame semantics.
- Relies on kernel endianness/types/macros: `__le*`, `cpu_to_le*`, `BIT`, `static_assert`, `offsetof`, `__packed`, `DECLARE_FLEX_ARRAY`, `__struct_group`.
- Cross-file dependency on driver-private types and ops through forward decl `struct il_priv`; actual use is in `.c` files that build/send these layouts.

Integration role:
- Shared contract between `common.c` command queue code and per-chip ops that serialize these structs into DMA-backed command buffers.
- Encodes two device generations in one header: many `3945` vs `4965` struct variants, plus wrapper structs like `il_rxon_cmd` / `il_addsta_cmd`.
- `struct il_rx_pkt` is the generic receive envelope that dispatch code uses to interpret firmware notifications and command completions.

Risks:
- ABI fragility: almost every structure is `__packed`; field order, size, and endianness must match firmware exactly.
- Mixed-generation overlap: wrapper structs are larger/supersets; callers must choose correct wire size when sending.
- Some notifications are variable-layout or partially documented. `struct il3945_rx_frame` is explicitly not safe to dereference directly because offsets depend on PHY stats length.
- Several comments encode behavioral requirements not enforced by types, e.g. RXON clearing station/txpower state, scan timing constraints, LQ table HT-vs-legacy rules.

Study notes:
- Treat this file as the firmware interface reference first and a normal header second.
- Start from `struct il_cmd_header`, `struct il_rx_pkt`, `struct il_tx_cmd`, `struct il_rxon_cmd`, and `struct il_addsta_cmd`; those are the core message families.
- The long comments are operationally important: they explain reset/association/scan/power sequencing that later code assumes rather than revalidates.
