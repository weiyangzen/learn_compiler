# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_eeprom.c

Source group: `group-002756-a53b50a4ee2e`
Grouped report: `Docs/researches/groups/group-002756-a53b50a4ee2e_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_eeprom.c`
Purpose: AR9003-family EEPROM/OTP handling and board-calibration application for ath9k. This file owns default/template EEPROM images, runtime restore/decompression, board-value programming into PHY/PMU registers, calibration interpolation, and per-rate TX power limit computation before exposing everything through `eep_ar9300_ops`.

Important symbols/configuration:
- Static template blobs `ar9300_default`, `ar9300_x113`, `ar9300_h112`, `ar9300_x112`, `ar9300_h116` are fully populated `struct ar9300_eeprom` presets keyed by `templateVersion`; `ar9300_eep_templates[]` and `ar9003_eeprom_struct_find_by_id()` let compressed EEPROM blocks reference them.
- Compression helpers `ar9300_comp_hdr_unpack()`, `ar9300_comp_cksum()`, `ar9300_uncompress_block()`, and `ar9300_compress_decision()` implement a small custom format with header fields `code/reference/length/major/minor`; only `_CompressNone` and `_CompressBlock` are handled here.
- Restore path `ar9300_eeprom_restore_internal()` probes flash/NVRAM and OTP base addresses (`AR9300_BASE_ADDR*`), validates headers, applies checksumed blocks, and seeds memory from `ar9300_default` before patching.
- Accessors `ath9k_hw_ar9300_get_eeprom()`, `ar9003_hw_get_tx_gain_idx()`, `ar9003_hw_get_rx_gain_idx()`, PAPRD helpers, and spur helpers expose EEPROM-derived configuration to the rest of ath9k.
- Board programming functions include antenna switch config (`ar9003_hw_ant_ctrl_apply()`), attenuation (`ar9003_hw_atten_apply()`), PMU/internal regulator (`ar9003_hw_internal_regulator_apply()`), tuning caps, quick-drop, XPA timing/bias, XLNA bias, thermometer, and MinCCA thresholds. `ath9k_hw_ar9300_set_board_values()` is the main orchestration point.
- Power logic includes generic interpolation (`interpolate()`, `ar9003_hw_power_interpolate()`), target-power lookup for legacy/CCK/HT20/HT40, regulatory CTL edge limiting, PAPRD scaling, calibration-pier interpolation, and register programming through `ar9003_hw_tx_power_regwrite()` and `ath9k_hw_ar9300_set_txpower()`.

Dependencies/integration:
- Heavily depends on `hw.h` register macros and ath9k services such as `ath9k_hw_nvram_read()`, `ath9k_hw_wait()`, `ath9k_hw_get_channel_centers()`, `ath9k_hw_get_scaled_power()`, and debug logging.
- Uses chip revision predicates everywhere (`AR_SREV_*`) to select address maps, PMU programming, antenna-diversity behavior, and per-chip PHY fields.
- Shares data-layout contracts with `ar9003_eeprom.h`; many fixed-size arrays and bit encodings must stay in lockstep.
- Hooks outward through `const struct eeprom_ops eep_ar9300_ops`, so higher-level init/reset/channel-change paths call into this file indirectly.

Risks:
- The EEPROM template data is large, repetitive, and hardware-specific; silent mistakes in tables or `templateVersion` selection would bias power/regulatory behavior without compile-time detection.
- `ath9k_hw_ar9300_check_eeprom()` and `ath9k_hw_ar9300_get_eeprom_rev()` are stubs returning constant success/zero, so deeper validation/versioning likely happens elsewhere or is missing here.
- Compression support is intentionally narrow; unsupported `code` values fail restore.
- Many routines assume exact packed layout and magic bitfields; any struct drift, endianness mishandling, or wrong `AR_SREV_*` branch writes bad hardware state.
- Some helpers use hard-coded constants or comments noting uncertainty, e.g. HT40 power increment forced to `0`, spur-channel getter returns `AR_NO_SPUR`, and `ath9k_hw_ar9300_set_addac()` is empty.

Study notes:
- Read this in layers: restore path first, then board-value application, then TX-power/regulatory path.
- The key runtime flow is `fill_eeprom` -> `set_board_values` -> `set_txpower`.
- CTL handling is easier to follow by separating “EEPROM target power interpolation” from “regulatory cap reduction” and then “register emission”.
