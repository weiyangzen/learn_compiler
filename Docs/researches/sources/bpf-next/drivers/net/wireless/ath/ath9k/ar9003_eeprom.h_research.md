# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9003_eeprom.h

Source group: `group-002756-a53b50a4ee2e`
Grouped report: `Docs/researches/groups/group-002756-a53b50a4ee2e_research.md`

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
