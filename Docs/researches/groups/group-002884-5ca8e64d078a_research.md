## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723x.c`

- Purpose: shared RTL8703B/RTL8723D-era support code for `rtw88` 8723x variants, exported as a single `rtw8723x_common` ops/config block.
- Important symbols: `rtw8723x_txagc` maps per-rate TX power registers; `__rtw8723x_lck()` runs RF LCK with pause/restore logic; `__rtw8723x_read_efuse()` parses common/HCI-specific EFUSE fields and applies validity fixes; `__rtw8723x_false_alarm_statistics()` snapshots and resets PHY counters; IQK helpers back up/restore MAC/BB/ADDA state and compare results; `__rtw8723x_fill_txdesc_checksum()` computes the 16-word descriptor checksum.
- Dependencies: relies heavily on `rtw_read*/write*`, `rtw_read_rf()/write_rf()`, `read_poll_timeout()`, debug categories, rate tables (`rtw_rate_section`, `rtw_rate_size`), and the layout/types/constants from `rtw8723x.h`.
- Integration role: this is the procedural backend behind the inline wrappers in `rtw8723x.h`; chip-specific frontends can reuse one implementation for EFUSE, MAC bring-up, coex init, TX power programming, calibration, and descriptor formatting.
- Risks: register programming is almost entirely magic-number driven; EFUSE repair logic hardcodes fallback policy (`crystal_cap=0x20`, built-in TX power table, antenna/board overrides); several paths branch on HCI type and return `-EOPNOTSUPP` for unsupported cases; counter-reset ordering in false-alarm code is delicate.
- Study notes: `rtw8723x_common` is the key abstraction. Read the file as “shared behavior + register maps + function table,” not as a standalone driver.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8723x.h`

- Purpose: public interface for 8723x common support, plus the register/bit definitions and EFUSE/IQK data structures that the shared C file consumes.
- Important symbols: `struct rtw8723x_efuse` with HCI-specific union tails, `struct rtw8723x_iqk_backup_regs`, and `struct rtw8723x_common` function-pointer table; enums define IQK paths/rounds/result slots; `iqkxy_to_s32()` and `iqk_mult()` implement the Q10.8 fixed-point helpers.
- Dependencies: includes `main.h`, `debug.h`, `phy.h`, and `reg.h`; inline wrappers assume the global `rtw8723x_common` has been defined and exported.
- Integration role: gives other 8723x-family code a stable call surface such as `rtw8723x_read_efuse()`, `rtw8723x_lck()`, `rtw8723x_false_alarm_statistics()`, and the inline IQK path/LTE grant helpers.
- Risks: many definitions are raw register offsets/bitmasks whose correctness is hardware-critical; packed EFUSE structs depend on exact layout; the wrappers are indirect calls, so any partially initialized `rtw8723x_common` would fail badly.
- Study notes: separate the file into three layers: EFUSE layout, IQK/calibration constants, and “API surface” via inline wrappers.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a.c`

- Purpose: main RTL8812A chip implementation, wiring shared `rtw88xxa` helpers together with 8812A-specific PHY status handling, calibration, LED control, queue/page layout, RFE definitions, and `rtw_chip_info`.
- Important symbols: `rtw8812a_query_phy_status()` adds CCK RSSI correction on top of `rtw88xxa_query_phy_status()`; `rtw8812a_do_lck()` performs RF LCK; `rtw8812a_iqk()` and its helpers implement a large multi-path TX/RX IQ calibration flow; `rtw8812a_phy_calibration()` runs IQK and then loads low-band/high-band AGC-diff tables; `rtw8812a_pwr_track()` delegates tracking to `rtw88xxa_phy_pwrtrack()`.
- Dependencies: uses generic Jaguar/xxA helpers from `rtw88xxa.*`, register/table data from `rtw8812a_table.*`, and core `rtw88` abstractions for EFUSE, DMA mapping, LED classdev, and coexistence.
- Integration role: `rtw8812a_hw_spec` is the central object consumed by bus glue; it binds ops, firmware name, queue topology, RF/BB/MAC tables, per-RFE power tracking tables, and coexistence tuning data into one chip descriptor.
- Risks: several ops are empty stubs (`cfg_ldo25`, coex configuration callbacks), so the effective behavior depends on defaults elsewhere; the IQK path is long, stateful, and timeout-driven, with many literal register values and retry heuristics; behavior varies by band, bus, `rfe_option`, and external PA/LNA flags.
- Study notes: treat this as the procedural half of 8812A support. The declarative hardware programming data lives in `rtw8812a_table.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a.h`

- Purpose: minimal public declaration for the RTL8812A chip spec.
- Important symbols: only `extern const struct rtw_chip_info rtw8812a_hw_spec;`.
- Dependencies: implicit dependency on the core `struct rtw_chip_info` definition from included headers in consumers.
- Integration role: bus-specific code such as `rtw8812au.c` imports this symbol and passes it through `driver_info`.
- Risks: nearly all chip-specific API is hidden behind the single exported descriptor, so any signature/name drift breaks consumers immediately.
- Study notes: this file is intentionally thin; the real interface is the `rtw_chip_info` object.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a_table.c`

- Purpose: declarative hardware data for RTL8812A: MAC/AGC/BB/RF init sequences, per-board BB power-gain pages, TX power limits, power-state transitions, and thermal power-tracking curves.
- Important symbols: `RTW_DECL_TABLE_PHY_COND(...)` and `RTW_DECL_TABLE_RF_RADIO(...)` expose loader-friendly tables such as `rtw8812a_mac_tbl`, `rtw8812a_agc_tbl`, `rtw8812a_bb_tbl`, `rtw8812a_rf_a_tbl`, `rtw8812a_rf_b_tbl`; `RTW_DECL_TABLE_BB_PG(...)` exports BB per-gain pages; `RTW_DECL_TABLE_TXPWR_LMT(...)` exports the large regulatory/power-limit matrix; `card_enable_flow_8812a`, `enter_lps_flow_8812a`, and `card_disable_flow_8812a` package power-sequence command arrays; `rtw8812a_rtw_pwr_track_tbl` and `_rfe3_tbl` provide thermal compensation curves.
- Dependencies: parsed by generic table/power-sequence loaders defined elsewhere; includes `main.h`, `phy.h`, and the matching header for extern declarations.
- Integration role: these constants are referenced directly from `rtw8812a_hw_spec` and from power-on/off paths, so they form most of the chip’s static hardware programming contract.
- Risks: the data is opaque and mostly unvalidated in this file; special marker words are mixed into raw register/value streams, and their exact semantics live in external table loaders; duplication between normal and `rfe3` tables increases drift risk.
- Study notes: read by category, not linearly. The most important split is init tables vs power limits vs sleep/power sequences vs thermal tracking tables.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812a_table.h`

- Purpose: extern declarations for all RTL8812A tables, power flows, and power-tracking structures.
- Important symbols: table exports (`rtw8812a_mac_tbl`, `rtw8812a_agc_tbl`, `rtw8812a_bb_tbl`, RF tables, TX power-limit table), power-flow arrays (`card_enable_flow_8812a`, `enter_lps_flow_8812a`, `card_disable_flow_8812a`), and the two `rtw_pwr_track_tbl` variants.
- Dependencies: consumers need the underlying `struct rtw_table`, `struct rtw_pwr_seq_cmd`, and `struct rtw_pwr_track_tbl` types from core headers.
- Integration role: separates the very large data file from procedural code in `rtw8812a.c`.
- Risks: name mismatches between declarations and macro-generated definitions would surface only at link time.
- Study notes: use this as an index into `rtw8812a_table.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8812au.c`

- Purpose: USB bus glue for RTL8812AU devices.
- Important symbols: `rtw_8812au_id_table` maps many Realtek and rebadged USB IDs to the same `rtw8812a_hw_spec`; `rtw_8812au_driver` hooks generic `rtw_usb_probe`/`rtw_usb_disconnect`; `module_usb_driver()` registers the driver.
- Dependencies: Linux USB core, generic `rtw_usb_*` entry points, and the exported 8812A chip spec.
- Integration role: this file is what actually binds physical USB adapters to the 8812A core implementation.
- Risks: matching is intentionally broad (`0xff/0xff/0xff` interface triples), and every listed ID shares identical chip ops despite vendor rebadging; `driver_info` stores a casted pointer, so the USB probe path must interpret it consistently.
- Study notes: no chip logic lives here; it is purely identification and driver registration.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a.c`

- Purpose: full RTL8814A chip backend covering EFUSE parsing, MAC/PHY bring-up, channel/bandwidth switching, spur/NBI workarounds, PHY status decoding, TX power programming, IQK, power tracking, coexistence hooks, and `rtw_chip_info` export.
- Important symbols: `rtw8814a_read_efuse()` derives bus-specific MAC address, RFE option, amplifier setup, RF type, antenna masks, and hardware capability; `rtw8814a_phy_set_param()` performs domain power-up, loads BB/AGC/RF tables, sets crystal cap, initializes TRX/CCK pathing, and starts PHY/power tracking; `rtw8814a_set_channel()` and helpers split band switching, RF channel programming, bandwidth setup, ADC-clock workaround, and spur calibration; `rtw8814a_query_phy_status()` decodes Jaguar-format reports for 4 RF paths; `rtw8814a_do_iqk()` runs a full multi-path IQK/LOK sequence; `rtw8814a_phy_pwrtrack()` applies thermal-based TXAGC/swing adjustment and optionally retriggers IQK.
- Dependencies: broad use of core headers plus `rtw8814a_table.h`, `rtw88xxa.h`, `regd.h`, `usb.h`, debug helpers, and generic PHY/power helpers.
- Integration role: `rtw8814a_hw_spec` binds the entire 8814A implementation to firmware name, queue/page layout, RF table set, RFE table families, and coexistence parameters for the rest of `rtw88`.
- Risks: this file is highly hardware- and cut-specific, with many workaround branches keyed on HCI type, USB speed, channel, bandwidth, RFE type, and silicon cut; direct register constants dominate; several ops remain empty stubs (`cfg_ldo25`, many coex setters); only RF path A has a thermal meter, so power tracking extrapolates to the other paths.
- Study notes: the file has a clean split between “boot/setup,” “runtime channel/bandwidth control,” “calibration,” and “thermal power tracking.” That structure matters more than the individual register writes.

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/rtw8814a.h`

- Purpose: EFUSE layout definitions and public chip-spec declaration for RTL8814A.
- Important symbols: `struct rtw8814au_efuse` and `struct rtw8814ae_efuse` model USB vs PCIe tails; `struct rtw8814a_efuse` combines common fields, four-path TX power indices, RFE/channel/crystal/thermal settings, and the bus-specific union; `static_assert(sizeof(struct rtw8814a_efuse) == 512)` enforces exact logical EFUSE size.
- Dependencies: depends on core types like `__le16`, `ETH_ALEN`, and `struct rtw_txpwr_idx`.
- Integration role: `rtw8814a_read_efuse()` in the C file casts raw logical EFUSE bytes to this packed layout, so these offsets are part of the driver’s hardware ABI.
- Risks: packed layout and hardcoded offsets must match firmware/ROM format exactly; any field drift corrupts parsing across both USB and PCIe variants.
- Study notes: the unionized tail is the main thing to remember; common fields end before bus-specific identity/MAC storage.
