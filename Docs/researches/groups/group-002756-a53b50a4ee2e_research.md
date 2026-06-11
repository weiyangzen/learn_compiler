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

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_eeprom.h`
Purpose: Defines the AR9300/AR9003 EEPROM ABI: constants, enums, packed on-media structs, and a few exported helpers consumed by the EEPROM implementation and hardware init code.

Important symbols/configuration:
- Size/count constants drive nearly every array in the implementation: calibration piers, target power counts, CTL counts, band-edge counts, EEPROM size/address bases, and PAPRD masks/scales.
- `enum ar9300_Rates` defines the canonical target-power index space `ar9300RateSize`; `ar9003_eeprom.c` fills and caps arrays in exactly this order before register programming.
- `enum CompressAlgorithm` documents legal compression codes for EEPROM blocks, though the `.c` file only implements a subset.
- Packed structs `ar9300_base_eep_hdr`, `ar9300_modal_eep_header`, `ar9300_cal_data_per_freq_op_loop`, `cal_tgt_pow_*`, `cal_ctl_data_*`, `ar9300_BaseExtension_1`, `ar9300_BaseExtension_2`, and the top-level `ar9300_eeprom` define the exact serialized layout expected in NVRAM/OTP and the static templates.
- OTP address macros (`AR9300_OTP_BASE`, `AR9300_OTP_STATUS`, `AR9300_OTP_READ_DATA`) are chip-revision-sensitive and feed direct register reads.

Dependencies/integration:
- Pulls in `linux/types.h` only; all hardware macros/types like `AR_EEPROM_MODAL_SPURS`, `struct ath_hw`, and `struct ath9k_channel` come from surrounding ath9k headers.
- Layout is consumed directly by `ar9003_eeprom.c` and indirectly by gain-table selection in `ar9003_hw.c` via `txrxgain`.

Risks:
- This header is ABI-critical: all structs are `__packed`, so field reordering or size changes would corrupt EEPROM decoding.
- Several feature bits are only documented in comments, not named masks, so consumers use raw bit literals (`BIT(n)` or hex masks); that increases maintenance risk.
- Macros like `AR9300_OTP_*` embed chip-specific address rules in the type layout header, tying data definitions to MMIO behavior.

Study notes:
- Treat this as the schema for the huge template literals in `ar9003_eeprom.c`.
- `base_ext1` and `base_ext2` are especially important because many runtime interpolations and optional features come from those extension fields rather than the main modal headers.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_hw.c`
Purpose: AR9003-family hardware attachment and chip-revision-specific init-table selection. This file maps detected silicon revisions to the correct MAC/BB/radio/SOC/gain/PCIe/DFS init arrays, sets hang-detection policy, and wires AR9003-specific ops into the generic ath9k hardware object.

Important symbols/configuration:
- `ar9003_hw_init_mode_regs()` is the main revision switch. For each `AR_SREV_*` variant it assigns `ah->iniMac`, `iniBB`, `iniRadio`, `iniSOC`, `iniModesRxGain`, `iniModesTxGain`, `iniModesFastClock`, `iniCckfirJapan2484`, `ini_dfs`, and PCIe SerDes arrays.
- `ar9003_tx_gain_table_mode0..7()` and `ar9003_rx_gain_table_mode0..3()` remap gain-table INI selections based on EEPROM-provided gain indices; `ar9003_hw_init_mode_gain_regs()` calls both.
- `ar9003_hw_configpcipowersave()` applies SerDes tables and some extra AR9462 ASPM/L1 fixups.
- MAC hang detection is implemented by `ath9k_hw_verify_hang()` and `ar9003_hw_detect_mac_hang()` using DMA debug registers and a repeated signature check (`WAIT_FRDONE` plus completion state `0x1`).
- `ar9003_hw_attach_ops()` installs private ops (`init_mode_gain_regs`, `init_hang_checks`, `detect_mac_hang`) and public ops (`config_pci_powersave`), then delegates to PHY/calib/MAC/AIC attach helpers.

Dependencies/integration:
- Depends on many generated/static initval headers; this file is the routing layer deciding which table set to use.
- Uses `ar9003_hw_get_tx_gain_idx()` / `ar9003_hw_get_rx_gain_idx()` from the EEPROM module, so EEPROM content directly influences init-table choice.
- `ath9k_hw_private_ops()` / `ath9k_hw_ops()` integration makes this a central attach-time bridge between common ath9k code and AR9003-specific implementations.

Risks:
- Very branch-heavy revision logic; a wrong `AR_SREV_*` match or missing init array would produce subtle bring-up failures.
- Gain-table mode selection silently falls back to mode 0/default when indices are out of range.
- Hang detection is heuristic and register-signature-based, so false positives/negatives depend on silicon behavior.

Study notes:
- Best read as a dispatch table, not an algorithmic file.
- The key connection to EEPROM is that hardware revision selects a baseline INI family, then EEPROM gain indices refine RX/TX gain tables afterward.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mac.c`
Purpose: AR9003 MAC/descriptor runtime support: TX descriptor formatting, TX status parsing, RX descriptor parsing for EDMA, interrupt decoding, and status-ring management.

Important symbols/configuration:
- `ar9003_set_txdesc()` builds an `ar9003_txc` descriptor from `struct ath_tx_info`, including pointer checksum, buffer addresses/lengths, retry/rate series, encryption key info, aggregation fields, PAPRD chain mask, and per-chain transmit powers.
- Descriptor length varies by chip revision (`0x18` for AR9462/AR9565, otherwise `0x17`), so descriptor layout interpretation is revision-sensitive.
- `ar9003_calc_ptr_chksum()` and `ar9003_hw_set_desc_link()` maintain the hardware-required checksum over link/data/length words when chaining descriptors.
- `ar9003_hw_get_isr()` collects async/sync/MAC interrupt causes, expands beacon misc bits, handles RAC vs non-RAC chips, feeds MCI ISR handling, and flags fatal PCIe-related conditions.
- `ar9003_hw_proc_txdesc()` consumes TX status ring entries (`ah->ts_ring`), validates descriptor identity, extracts retries/RSSI/BA bitmap/error flags, and zeroes the consumed slot.
- `ath9k_hw_process_rxdesc_edma()` parses EDMA RX status into `struct ath_rx_status`, including key index, RSSI, GI/STBC/BW metadata, aggregate flags, EVM, delimiter CRC flags, decrypt-busy, and PHY/MIC/CRC/key-miss error mapping.
- `ath9k_hw_reset_txstatus_ring()` and `ath9k_hw_setup_statusring()` manage the hardware-visible TX status ring base/end addresses.

Dependencies/integration:
- Depends on descriptor/register definitions from `ar9003_mac.h` and broad ath9k helpers/macros from `hw.h`.
- Interrupt handling integrates with MCI via `ar9003_mci_get_isr()` when enabled.
- Exported RX helpers and ring setup functions are used by higher-level ath9k data path code outside this file.

Risks:
- Descriptor code is highly bitfield-dense; mistakes in first/middle/last aggregate handling or power/key flags can break DMA or on-air behavior.
- The RX parser intentionally interprets some PHY errors differently for non-last A-MPDU subframes; that nuance is easy to regress.
- TX status handling relies on `ah->ts_tail` ring discipline and clears consumed status entries in place.

Study notes:
- The most useful reading order is TX descriptor write path, then TX status readback, then RX EDMA parsing.
- Compare this file with `ar9003_mac.h` side-by-side; field names here are mostly raw register macros applied directly to packed descriptor words.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_mac.h`
Purpose: Descriptor-format and MAC-specific constant definitions for AR9003, plus prototypes for the MAC helper functions implemented in `ar9003_mac.c`.

Important symbols/configuration:
- Bitfield macros like `AR_DescId`, `AR_TxRxDesc`, `AR_TxQcuNum`, `AR_BufLen`, `AR_TxPtrChkSum`, and `AR_PAPRDChainMask` define the on-ring descriptor encoding used by the TX path.
- `MAP_ISR_S2_*` constants are used when expanding beacon-misc interrupt bits in ISR handling.
- Packed/aligned descriptor structs:
  - `struct ar9003_rxs`: RX status descriptor with 12 words.
  - `struct ar9003_txc`: TX control descriptor with 24 control words plus padding to 128 bytes.
  - `struct ar9003_txs`: TX status descriptor with 9 words.
- Function prototypes expose MAC attach, RX buffer programming, RX descriptor parsing, and TX status ring setup/reset.

Dependencies/integration:
- Included by `ar9003_mac.c`; also relies on shared ath9k types like `struct ath_hw`, `struct ath_rx_status`, and `enum ath9k_rx_qtype` from other headers.
- The exact struct layouts are hardware ABI and must match what DMA engines read/write.

Risks:
- These packed descriptor structs are wire-format/MMIO contracts; alignment, padding, or field-count changes are breaking changes.
- Macro naming is low-level and sparse; understanding often requires reading the `.c` consumer alongside it.

Study notes:
- This header is best treated as the descriptor schema for `ar9003_mac.c`.
- The `pad[8]` in `struct ar9003_txc` is not incidental; it preserves cache-line-sized descriptor layout expected by hardware.
