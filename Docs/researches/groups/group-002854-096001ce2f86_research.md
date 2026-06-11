## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.c`
Purpose: RF control for the RTL8225-SE radio attached to RTL8187SE/RTL8180-class hardware. It handles 3-wire RF register access, power/channel programming, and the full bring-up / shutdown sequence.

Important symbols/configuration:
- Large static tables drive hardware state: `RF_GAIN_TABLE`, `cck_ofdm_gain_settings`, `rtl8225se_chan`, `ZEBRA_AGC`, `OFDM_CONFIG`.
- `rtl8187se_three_wire_io()` is the low-level serial RF transaction engine using `SW_3W_*`, `SI_DATA_REG`, `rf_sw_config`, and `REG_ADDR1(0x84)`.
- `rtl8187se_rf_readreg()` / `rtl8187se_rf_writereg()` pack 4-bit RF addresses with 12-bit payloads.
- `rtl8225se_rf_init()` is the main sequencing routine: revision probe (`d_cut`), page 0/page 1 RF programming, gain table load, optional crystal calibration from `priv->xtal_*`, PHY/BB programming, and RF/BB enable.
- `rtl8225se_rf_set_channel()` maps mac80211 channel config to `rtl8225se_chan[]` and reapplies TX power through `rtl8225sez2_rf_set_tx_power()`.

Dependencies/integration:
- Uses mac80211 channel conversion and `struct ieee80211_hw`.
- Depends on `rtl8180.h`, `rtl8225se.h`, shared CSR/register macros from `rtl818x.h`, and platform I/O helpers like `rtl818x_ioread*`, `rtl818x_iowrite*`, `rtl8180_set_anaparam`.
- Exports `rtl8225se_ops` through `rtl8187se_detect_rf()` for higher-level driver selection.

Risks:
- Heavy reliance on undocumented magic constants and exact sleep/delay timing.
- Limited validation: unimplemented transaction lengths only log errors; channel indexing assumes valid 1..14 input.
- Read/write code casts raw byte buffers to `u16 *`/`u32 *`; this is hardware-driver style code but is alignment- and endianness-sensitive.

Study notes:
- The init path is best read as a staged script: RF page setup, gain loading, calibration, PHY tables, RF enable, initial gain.
- Channel power comes from `priv->channels[channel - 1].hw_value`, split into CCK low byte and OFDM high byte.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/rtl8225se.h`
Purpose: Local definitions for RTL8225-SE support on RTL8187SE/RTL8180-family hardware.

Important symbols/configuration:
- Analog power constants: `RTL8225SE_ANAPARAM_ON/OFF`, `RTL8225SE_ANAPARAM2_ON/OFF`, `RTL8225SE_ANAPARAM3`.
- `enum rtl8187se_power_state` names the radio power states.
- Inline helpers `rtl8225se_write_phy_ofdm()` and `rtl8225se_write_phy_cck()` wrap `rtl8180_write_phy()`, with CCK writes OR-ing `0x10000`.

Dependencies/integration:
- Declares the RF entry points consumed by the parent driver: `rtl8187se_detect_rf()`, `rtl8225se_rf_init()`, `rtl8225se_rf_stop()`, `rtl8225se_rf_set_channel()`.
- Includes a declaration for `rtl8225se_rf_conf_erp()` but no definition is visible in this subset.

Risks:
- Header exposes magic analog constants without local documentation beyond brief comments.
- The undeclared-in-subset `rtl8225se_rf_conf_erp()` is a visible integration point to verify elsewhere.

Study notes:
- This header is thin; the main value is mapping PHY write intent and analog power-state constants back to the implementation in `rtl8225se.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/sa2400.c`
Purpose: RF tuning backend for Philips SA2400 radios on RTL8180 hardware.

Important symbols/configuration:
- `sa2400_chan[]` maps 2.4 GHz channels to SA2400 register values.
- `write_sa2400()` uses MAC-driven 3-wire style programming via `RFPinsOutput`; software 3-wire is explicitly not used.
- `sa2400_write_phy_antenna()` selects antenna defaults and special channel-14 attenuation bits.
- `sa2400_rf_calc_rssi()` converts hardware SQ/RSSI fields using `sa2400_rf_rssi_map[]`.
- `sa2400_rf_init()` performs analog power setup, VCO/filter/DC calibration, loopback-based calibration for analog PHY, then baseband config.

Dependencies/integration:
- Depends on PCI/delay/mac80211 headers plus `rtl8180.h` and `sa2400.h`.
- Consumes `priv->rfparam`, `priv->anaparam`, `priv->channels[]`, `priv->csthreshold`, and shared CSR helpers.
- Publishes `sa2400_rf_ops` with `.calc_rssi`, unlike the RTL8225-SE ops shown earlier.

Risks:
- Calibration sequence is highly stateful and timing-dependent.
- RSSI conversion is approximate; comment admits the mapping should be recalculated to avoid multiply/divide.
- `channel - 1` indexing again assumes validated channel input.

Study notes:
- This file is a good contrast with RTL8225 code: same `rtl818x_rf_ops` abstraction, different RF bus semantics and calibration flow.
- The analog-vs-digital PHY split is central to understanding `anaparam` and `firdac` handling.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/sa2400.h`
Purpose: SA2400-specific constants and public RF ops declaration.

Important symbols/configuration:
- Antenna and analog power constants: `SA2400_ANTENNA`, `SA2400_DIG_ANAPARAM_PWR1_ON`, `SA2400_ANA_ANAPARAM_PWR1_ON`, `SA2400_ANAPARAM_PWR0_ON`.
- `SA2400_MAX_SENS` documents maximum RX sensitivity in dBm.
- `SA2400_REG4_FIRDAC_SHIFT` names a bit position used during init.

Dependencies/integration:
- Exposes `extern const struct rtl818x_rf_ops sa2400_rf_ops;` for parent-driver RF selection.

Risks:
- Minimal documentation for how these constants were derived.

Study notes:
- Mostly a lookup companion to `sa2400.c`; useful for decoding the init sequence.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/Makefile`
Purpose: Build description for the `rtl8187` USB driver.

Important symbols/configuration:
- `rtl8187-objs := dev.o rtl8225.o leds.o rfkill.o` defines the composite module objects.
- `obj-$(CONFIG_RTL8187) += rtl8187.o` ties build inclusion to Kconfig.
- `ccflags-y += -I $(src)/..` adds the parent directory include path, needed for shared `rtl818x.h` access.

Dependencies/integration:
- `leds.o` is always in the object list here, but its body is gated internally by `CONFIG_RTL8187_LEDS`.
- The object layout matches the code split: core device logic, RF backend, LED support, rfkill support.

Risks:
- None in logic; main study point is how Kbuild composes the module.

Study notes:
- This file shows the integration boundary of the `rtl8187` driver subset more clearly than the C files.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/dev.c`
Purpose: Main mac80211 USB driver for RTL8187/RTL8187B devices: probe/remove, HW init, TX/RX URBs, configuration, interface lifecycle, beaconing, and EEPROM parsing.

Important symbols/configuration:
- `rtl8187_table[]` matches supported USB IDs and tags each with `DEVICE_RTL8187` or `DEVICE_RTL8187B`.
- `rtl818x_rates[]` / `rtl818x_channels[]` seed the supported band tables copied into `priv`.
- USB register access helpers: async control-write path (`rtl8187_iowrite_async()`), PHY writer `rtl8187_write_phy()`.
- TX/RX hot paths: `rtl8187_tx()`, `rtl8187_tx_cb()`, `rtl8187_rx_cb()`, plus `rtl8187_init_urbs()` and `rtl8187b_init_status_urb()`.
- Hardware init split: `rtl8187_init_hw()` for 8187, `rtl8187b_init_hw()` for 8187B, both using RF ops selected by `rtl8187_detect_rf()`.
- mac80211 glue: `rtl8187_ops`, `rtl8187_start/stop`, `rtl8187_config`, `rtl8187_bss_info_changed`, `rtl8187_conf_tx`, multicast/filter hooks, TSF getter.
- EEPROM parsing in `rtl8187_probe()` extracts MAC, per-channel tx power, power base, ASIC revision, chip revision, and rfkill GPIO mask.

Dependencies/integration:
- Depends on USB core, eeprom_93cx6, mac80211, and local headers `rtl8187.h`, `rtl8225.h`, `rfkill.h`, optional `leds.h`.
- Uses RF backend via `priv->rf->init/stop/set_chan` and shared register map from `rtl818x.h`.
- mac80211 owns sequencing via `ieee80211_register_hw()` and `struct ieee80211_ops`.

Risks:
- Many hard-coded register addresses outside the CSR struct (`0xFFFE`, `0xFFF0`, `0xFE41`, etc.) with sparse explanation.
- TX status on non-B hardware is approximate: retry count is cumulative and later redistributed in `rtl8187_work()`.
- Probe/setup path mixes legacy chip quirks, EEPROM layout branches, and device-ID inconsistencies; easy area for regression.
- Error handling is typical kernel style but some USB control calls do not inspect return codes directly.

Study notes:
- The file has three major layers: USB transport/register access, chip-family bring-up, mac80211 integration.
- `priv->is_rtl8187b` is the main branch variable shaping queue count, init tables, tx/rx headers, and status handling.
- The comments around RTS/CTS, beacon scheduling, and retry count explain several non-obvious hardware behaviors.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.c`
Purpose: Optional LED control for RTL8187 using the Linux LED subsystem.

Important symbols/configuration:
- Entire file is gated by `#ifdef CONFIG_RTL8187_LEDS`.
- `led_turn_on()` / `led_turn_off()` drive hardware through `GPIO0` or `PGSELECT` bits depending on `ledpin`.
- `rtl8187_led_brightness_set()` maps LED subsystem brightness events to delayed work, with special handling for the radio LED versus tx/rx blink LEDs.
- `rtl8187_leds_init()` chooses the physical LED control method from EEPROM customer ID and registers `radio`, `tx`, and `rx` classdevs.
- `rtl8187_leds_exit()` unregisters and cancels delayed work.

Dependencies/integration:
- Depends on mac80211, USB, EEPROM helpers, `rtl8187.h`, and local `leds.h`.
- Uses `priv->conf_mutex`, `priv->vif`, delayed work, and `wiphy_name()`-based LED naming.
- Init/exit are called from probe/disconnect in `dev.c`.

Risks:
- `rtl8187_led_brightness_set()` uses a function-static `radio_on`, so state is shared across instances rather than per-device.
- LED hardware access is skipped when `priv->vif` is unset or unspecified; that protects shutdown but may hide state transitions.
- Customer-ID mapping is vendor-driver-derived and incomplete by nature.

Study notes:
- Good example of policy split: EEPROM/customer ID decides pin, LED subsystem decides trigger semantics, delayed work performs serialized hardware I/O.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/leds.h`
Purpose: LED-related types, constants, and public function declarations for RTL8187.

Important symbols/configuration:
- `RTL8187_LED_MAX_NAME_LEN` bounds LED class device names.
- Enumerates LED control methods: `LED_PIN_LED0`, `LED_PIN_LED1`, `LED_PIN_GPIO0`, `LED_PIN_HW`.
- Enumerates EEPROM customer IDs used to select LED policy.
- `struct rtl8187_led` packages device pointer, `led_classdev`, pin selection, name buffer, and `is_radio`.

Dependencies/integration:
- Only active under `CONFIG_RTL8187_LEDS`.
- Declares `rtl8187_leds_init()` and `rtl8187_leds_exit()`.

Risks:
- None beyond the narrow EEPROM-ID assumptions baked into the enum set.

Study notes:
- This header makes the LED policy data model explicit; most runtime behavior lives in `leds.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.c`
Purpose: Hardware rfkill polling and state reporting for RTL8187.

Important symbols/configuration:
- `rtl8187_is_radio_enabled()` samples GPIO state by manipulating `GPIO0` and reading `GPIO1`, masked by `priv->rfkill_mask`.
- `rtl8187_rfkill_init()` sets initial state and starts wiphy rfkill polling.
- `rtl8187_rfkill_poll()` re-samples under `conf_mutex` and updates `wiphy_rfkill_set_hw_state()` on changes.
- `rtl8187_rfkill_exit()` stops polling.

Dependencies/integration:
- Depends on USB/mac80211 plus `rtl8187.h` and `rfkill.h`.
- `priv->rfkill_mask` is chosen during EEPROM parsing in `rtl8187_probe()`.

Risks:
- Naming is slightly confusing: `rtl8187_is_radio_enabled()` feeds `priv->rfkill_off`, and printed strings describe switch position rather than availability.
- GPIO probing is side-effectful because it writes `GPIO0` before reading `GPIO1`.

Study notes:
- The driver uses polling rather than interrupts for rfkill, matching the hardware simplicity shown here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rfkill.h`
Purpose: Small public interface for RTL8187 rfkill support.

Important symbols/configuration:
- Declares `rtl8187_rfkill_init()`, `rtl8187_rfkill_poll()`, and `rtl8187_rfkill_exit()`.

Dependencies/integration:
- Included by `dev.c` and implemented by `rfkill.c`.

Risks:
- None; purely declarative.

Study notes:
- Header is intentionally minimal because all rfkill state lives in `struct rtl8187_priv`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rtl8187.h`
Purpose: Private driver header for RTL8187/RTL8187B, defining EEPROM offsets, request codes, packet header layouts, per-device state, and register accessor APIs.

Important symbols/configuration:
- EEPROM layout constants: `RTL8187_EEPROM_*`.
- USB vendor request constants: `RTL8187_REQT_READ/WRITE`, `RTL8187_REQ_GET_REG/SET_REG`.
- RX/TX descriptor structs for both 8187 and 8187B (`rtl8187_rx_hdr`, `rtl8187b_rx_hdr`, `rtl8187_tx_hdr`, `rtl8187b_tx_hdr`).
- `struct rtl8187_vif` stores delayed beacon work.
- `struct rtl8187_priv` is the central state object: CSR map, RF ops, vif, mutexes, channel/rate tables, anchored URBs, LED state, tx power base, ASIC/hw rev, rx queue, EDCA fields, IO DMA buffer, rfkill state, seqno, and tx-status queue.
- Inline I/O helpers delegate to `_idx` functions implemented elsewhere.

Dependencies/integration:
- Includes shared `rtl818x.h` and local `leds.h`.
- The register accessor prototypes are implemented in `rtl8225.c`, not in this header or `dev.c`.

Risks:
- Header couples many subsystems into one `priv` layout, so field semantics are spread across files.
- Packed RX/TX header interpretation must stay ABI-accurate with hardware USB payload formats.

Study notes:
- This file is the best map for cross-file navigation; almost every C file manipulates `struct rtl8187_priv`.
- Cacheline alignment around `b_tx_status` and `io_dmabuf` signals performance/concurrency sensitivity.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rtl8225.c`
Purpose: RF backend for RTL8225 family radios on RTL8187/RTL8187B, plus USB control-register accessors used across the driver.

Important symbols/configuration:
- `rtl818x_ioread*_idx()` / `rtl818x_iowrite*_idx()` implement serialized USB control transfers guarded by `priv->io_mutex`.
- RF access has two transport modes: `rtl8225_write_bitbang()` for early ASICs and `rtl8225_write_8051()` for later ones; `rtl8225_write()` dispatches on `priv->asic_rev`.
- `rtl8225_read()` performs manual RF readback via `RFPins*`.
- Large gain/AGC/power/channel tables define several radio variants: plain `rtl8225`, `rtl8225z2`, and `rtl8225z2_b`.
- Variant-specific init and tx-power routines: `rtl8225_rf_init()`, `rtl8225z2_rf_init()`, `rtl8225z2_b_rf_init()`, plus their power setters.
- `rtl8187_detect_rf()` probes registers 8/9 to distinguish RTL8225 vs RTL8225z2 for non-B devices, while 8187B always uses `rtl8225z2_b_ops`.

Dependencies/integration:
- Uses USB/mac80211, `rtl8187.h`, and `rtl8225.h`.
- Supplies both shared I/O helpers and the `rtl818x_rf_ops` chosen in `dev.c`.

Risks:
- Extremely table- and magic-value-heavy; correctness depends on undocumented sequencing and register values.
- USB control message return values are ignored in the low-level accessors.
- RF read/write paths manipulate pin state directly and assume strict timing via `udelay()/msleep()`.

Study notes:
- This file mixes two responsibilities: generic RTL8187 register transport and radio-specific tuning. That coupling is historical but important when tracing dependencies.
- The RF variant selection logic is simple but critical because it chooses different init scripts and tx-power behavior.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8187/rtl8225.h`
Purpose: RTL8225-specific constants and inline PHY write wrappers for RTL8187-family devices.

Important symbols/configuration:
- Analog parameter constants for RTL8187 and RTL8187B radio-on/off transitions.
- `rtl8187_detect_rf()` declaration exposes runtime radio selection.
- Inline `rtl8225_write_phy_ofdm()` and `rtl8225_write_phy_cck()` wrap `rtl8187_write_phy()`; CCK writes set bit `0x10000`.

Dependencies/integration:
- Used by `dev.c` and `rtl8225.c` to share radio/PHY semantics.

Risks:
- None by itself; mostly constant definitions.

Study notes:
- Compare with `rtl8225se.h`: same pattern, different analog constants and PHY writer backend.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl818x.h`
Purpose: Shared register map and common RF/descriptor definitions for multiple Realtek RTL818x drivers.

Important symbols/configuration:
- `struct rtl818x_csr` models the hardware CSR block, including many unions for chip-family-specific register reuse.
- Defines command bits, interrupt bits, TX/RX config flags, EEPROM command modes, MSR values, contention settings, RF pin registers, and more.
- Raw-address macros `REG_ADDR1/2/4` and aliases like `SW_3W_DB0`, `SW_3W_CMD1`, `SI_DATA_REG` expose non-struct-mapped registers for RTL8187SE.
- `struct rtl818x_rf_ops` is the cross-driver RF abstraction: `.init`, `.stop`, `.set_chan`, optional `.calc_rssi`.
- `enum rtl818x_tx_desc_flags` and `enum rtl818x_rx_desc_flags` define descriptor bit meanings shared across chips.

Dependencies/integration:
- Included by both RTL8180/8187-family drivers and their RF backends.
- Central ABI-like contract for register offsets and descriptor interpretation.

Risks:
- Extensive union/overlay use means the same offsets have different meanings by chip; callers must already know the active hardware family.
- Address macros rely on a local variable named `priv`, which is convenient but non-obvious and easy to misuse outside current coding style.

Study notes:
- This header is the shared hardware Rosetta stone for the subset. Most “magic” register references in the C files become readable here.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/8188e.c`
Purpose: RTL8188EU-specific subdriver logic inside the newer `rtl8xxxu` mac80211 USB driver: chip identification, init tables, channel/power/rate control, IQ calibration, power transitions, firmware load, and LED behavior.

Important symbols/configuration:
- Large init tables: `rtl8188e_mac_init_table`, `rtl8188eu_phy_init_table`, `rtl8188e_agc_table`, `rtl8188eu_radioa_init_table`.
- Rate-adaptation data is embedded as tables (`retry_penalty*`, `rssi_threshold`, `n_threshold_*`, `dynamic_tx_rpt_timing`) plus control routines like `rtl8188e_rate_decision()` and `rtl8188e_handle_ra_tx_report2()`.
- `rtl8188eu_identify_chip()` sets `priv->rtl_chip`, path counts, chip cut, vendor encoding, and endpoint config.
- `rtl8188eu_config_channel()` handles 20/40 MHz mode, control-sideband placement, and RF bandwidth programming.
- `rtl8188eu_parse_efuse()` extracts MAC, tx power indexes, and crystal cap.
- IQ calibration path centers on `rtl8188eu_phy_iqcalibrate()` / `rtl8188eu_phy_iq_calibrate()` with path-A-only routines.
- Power sequencing is explicit state-machine code: disabled/emu/active/lps transitions, plus `rtl8188e_enable_rf()` / `rtl8188e_disable_rf()`.

Dependencies/integration:
- Depends on shared `regs.h` and `rtl8xxxu.h`, plus many generic helper routines (`rtl8xxxu_*`, `rtl8723a/8723au_*`, `rtl8188f_set_tx_power()`).
- Exports one `struct rtl8xxxu_fileops rtl8188eu_fops` table wiring chip-specific behavior into the common driver.

Risks:
- Very large amount of vendor-derived register scripting with limited high-level documentation.
- Some features are intentionally unsupported, notably chip cut I.
- Rate control and power training are complicated enough that off-by-one or invalid-mask issues would be hard to detect without runtime tracing.

Study notes:
- This file is more framework-oriented than the older `rtl8187` code: almost everything plugs into `rtl8xxxu_fileops`.
- 8188EU reuses helpers from other chips; those cross-chip links are visible in the ops table and are worth following in a wider study.

## `sources/bpf-next/drivers/net/wireless/realtek/rtl8xxxu/8188f.c`
Purpose: RTL8188FU-specific subdriver for `rtl8xxxu`, covering chip detection, efuse parsing, TX power programming, spur workaround, PHY/RF init, IQ/LC calibration, power-state sequencing, RF enable/disable, and crystal-cap tuning.

Important symbols/configuration:
- Large init tables: `rtl8188f_mac_init_table`, `rtl8188fu_phy_init_table`, `rtl8188f_agc_table`, and two RF init tables selected by `priv->chip_cut`.
- `rtl8188f_channel_to_group()` and `rtl8188f_set_tx_power()` convert channel/bandwidth into grouped power indexes from efuse.
- `rtl8188f_spur_calibration()` is a notable chip-specific workaround using PSD measurements and CSI masks on selected channels.
- `rtl8188fu_config_channel()` programs channel, bandwidth, sideband, RF BW, filter BW, and related BB settings.
- `rtl8188fu_parse_efuse()` validates tx-power indexes, loads diffs, and stores crystal cap.
- Calibration code includes LC calibration (`rtl8188f_phy_lc_calibrate()`) and detailed path-A IQK routines with save/restore of BB/MAC/RF context.
- `rtl8188fu_fops` binds all chip-specific operations into the common `rtl8xxxu` driver.

Dependencies/integration:
- Uses shared `regs.h`, `rtl8xxxu.h`, and many generic rtl8xxxu helpers.
- Reuses generic ops for rate mask/reporting while overriding channel config, tx power, crystal cap, and calibrations.

Risks:
- Power sequencing and IQK are highly stateful and timing-sensitive.
- Spur calibration modifies several BB masks conditionally; channel-specific regressions are a plausible risk area.
- One visible oddity: `val8 = rtl8xxxu_write8(priv, 0x27, 0x35);` in `rtl8188f_emu_to_active()` reads like an accidental assignment from a `void`-style helper; worth verifying in surrounding codebase.

Study notes:
- Compared with 8188EU, this file shows more explicit chip-cut branching and more channel-specific RF workaround logic.
- The `rtl8188fu_fops` table is the fastest summary of what this chip overrides versus inherits from the common framework.
