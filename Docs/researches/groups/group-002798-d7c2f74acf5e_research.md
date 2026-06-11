## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965-rs.c`
Purpose: 4965-specific mac80211 rate control implementation. It maintains per-station link-quality state, translates between firmware `rate_n_flags` and mac80211 rate indices, builds firmware retry tables, reacts to TX status, and searches across legacy/SISO/MIMO2/SGI/antenna combinations.

Important symbols/configuration:
- Static rate metadata: `il_rates[]`, `rs_ht_to_legacy[]`, `ant_toggle_lookup[]`, `il_rate_mcs[]`.
- Tunables: `RATE_MAX_WINDOW`, `RATE_MIN_FAILURE_TH`, `RATE_MIN_SUCCESS_TH`, `IL_MISSED_RATE_MAX`, `RATE_SCALE_FLUSH_INTVL`, `IL_NUMBER_TRY`, `IL_HT_NUMBER_TRY`.
- Throughput models: `expected_tpt_legacy`, `expected_tpt_siso20MHz`, `expected_tpt_siso40MHz`, `expected_tpt_mimo2_20MHz`, `expected_tpt_mimo2_40MHz`.
- Core state/logic: `il4965_rs_collect_tx_data()`, `il4965_rate_n_flags_from_tbl()`, `il4965_rs_get_tbl_info_from_mcs()`, `il4965_rs_get_lower_rate()`, `il4965_rs_rate_scale_perform()`, `il4965_rs_fill_link_cmd()`.
- mac80211 hooks: `il4965_rs_tx_status()`, `il4965_rs_get_rate()`, `rs_4965_ops`, `il4965_rate_control_register()`.

Dependencies:
- mac80211 rate control and aggregation APIs (`ieee80211_start_tx_ba_session`, `ieee80211_stop_tx_ba_session`, `rate_control_ops`).
- Driver-private state and firmware command path from `common.h`/`4965.h`, especially `struct il_lq_sta`, `struct il_scale_tbl_info`, `il_send_lq_cmd()`.

Integration role:
- Bridges runtime TX feedback into firmware link-quality commands.
- Chooses initial TX rate for mac80211 and keeps firmware retry chains aligned with driver state.
- Drives aggregation enablement based on per-TID traffic load.
- Optional debugfs hooks expose/override rate selection state when `CONFIG_MAC80211_DEBUGFS` is enabled.

Risks:
- Index conversion is fragile: HT/legacy share tables but HT skips 9M, and 5 GHz offset handling is manual in multiple places.
- Search/active table synchronization can drift from firmware; `missed_rate_counter` exists specifically to recover from that.
- Many hard-coded thresholds and expected-throughput tables encode old device-specific assumptions.
- State machine is large and branchy; antenna/GF/SGI constraints are easy to violate if changed casually.
- Debugfs fixed-rate override can bypass normal safety checks except for antenna validity.

Study notes:
- Read `il4965_rs_rate_scale_perform()` first; it is the main policy engine.
- Then trace `il4965_rs_fill_link_cmd()` to see how a chosen mode becomes a firmware retry table.
- The `*_move_*_to_other()` helpers implement mode-search transitions; they are the key to understanding legacy/SISO/MIMO exploration.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965.c`
Purpose: 4965 device-specific core implementation. It handles firmware bootstrap/load verification, EEPROM access, LED control, RXON commit/channel switching, TX power calculation, temperature calibration, association/AP post-processing, and publishes the 4965 `il_ops`/`il_cfg`.

Important symbols/configuration:
- Firmware flow: `il4965_verify_ucode()`, `il4965_verify_bsm()`, `il4965_load_bsm()`, `il4965_set_ucode_ptrs()`, `il4965_init_alive_start()`.
- EEPROM helpers: `il4965_eeprom_acquire_semaphore()`, `il4965_eeprom_release_semaphore()`, `il4965_eeprom_check_version()`, `il4965_eeprom_get_mac()`.
- TX power machinery: `back_off_table[]`, `gain_table[][]`, `tx_power_cmp_tble[]`, `il4965_fill_txpower_tbl()`, `il4965_send_tx_power()`.
- Temperature handling: `il4965_hw_get_temperature()`, `il4965_is_temp_calib_needed()`, `il4965_temperature_calib()`.
- Radio config / association: `il4965_send_rxon_assoc()`, `il4965_commit_rxon()`, `il4965_hw_channel_switch()`, `il4965_post_associate()`, `il4965_config_ap()`.
- Exported integration points: `const struct il_ops il4965_ops`, `struct il_cfg il4965_cfg`, `MODULE_FIRMWARE(...)`.

Dependencies:
- Kernel PCI/DMA/mac80211 infrastructure.
- Shared iwlegacy helpers/types from `common.h` and register/ABI definitions from `4965.h`.
- Device firmware ABI: host commands (`C_RXON`, `C_TX_PWR_TBL`, `C_CHANNEL_SWITCH`, `C_LEDS`) and bootstrap/BSM register programming.

Integration role:
- Supplies the 4965-specific backend used by common iwlegacy code through `il4965_ops`.
- Encodes firmware file/API expectations (`iwlwifi-4965-2.ucode`, API min/max both `2`).
- Converts EEPROM + alive/stats data into runtime RF/txpower settings and association state transitions.

Risks:
- Firmware/bootstrap path is register-heavy and failure-sensitive; several paths queue a restart if verification/pointer programming fails.
- TX power calculation mixes EEPROM calibration, regulatory caps, temperature, voltage, MIMO attenuation, and gain-table indexing; off-by-one or range mistakes can silently miscalibrate RF output.
- `commit_rxon` has association/unassociation sequencing rules and station-table side effects; incorrect changes can desynchronize uCode station state or keys.
- Temperature logic depends on signed 23-bit telemetry and mode-specific calibration constants.

Study notes:
- `il4965_load_bsm()` + `il4965_set_ucode_ptrs()` describe the firmware boot chain clearly.
- `il4965_fill_txpower_tbl()` is the central RF math path; pair it with the explanatory comments in `4965.h`.
- `il4965_cfg` is the quickest summary of hardware capabilities, firmware contract, and driver feature flags.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/4965.h`
Purpose: 4965-specific public header for the iwlegacy driver. It declares exported entry points and concentrates hardware/firmware constants, queue/register layouts, temperature/txpower documentation, and low-level Flow Handler register definitions.

Important symbols/configuration:
- External integration: `extern struct il_cfg il4965_cfg;`, `extern const struct il_ops il4965_ops;`, `extern struct il_mod_params il4965_mod_params;`.
- Functional prototypes for RX/TX, station management, scan, EEPROM, calibration, MAC80211 handlers, and rate helpers.
- Hardware bounds and capabilities: `IL49_RTC_*`, `IL49_NUM_*`, `IL4965_EEPROM_IMG_SIZE`, `IL4965_DEFAULT_TX_RETRY`.
- Temperature/TX power constants and formulas: `TEMPERATURE_CALIB_*`, `IL_TX_POWER_*`, channel attenuation groups, compensation constants.
- Data structures/ABI-relevant layout: `struct il4965_scd_bc_tbl`.
- Flow Handler/MMIO register map: `FH49_*` definitions for RX/TX DMA, queue base pointers, keep-warm buffer, status/error registers.

Dependencies:
- Relies on `struct il_priv` and many driver/core types defined elsewhere.
- Serves both implementation files and shared/common code that need 4965-specific constants or hooks.

Integration role:
- Defines the compile-time contract between `4965.c`, `4965-rs.c`, other 4965 source files, and shared iwlegacy infrastructure.
- Acts as the inline hardware spec for queue programming, memory ranges, and txpower/temperature math.

Risks:
- This header mixes prototypes, runtime constants, and extensive hardware documentation; edits can have broad impact.
- Several constants are duplicated conceptually with firmware ABI behavior and gain-table assumptions in `4965.c`; drift would be dangerous.
- Register macros are low-level and numerous; incorrect reuse could corrupt DMA/FH programming.

Study notes:
- The long TX power and temperature comment blocks are not filler; they explain the algorithm implemented in `4965.c`.
- `FH49_*` macros are the map needed to understand queue setup and DMA interaction in the device-specific code.
- `IL4965_FIRST_AMPDU_QUEUE` and queue-count macros are relevant when tracing aggregation scheduling.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/Kconfig`
Purpose: kernel configuration for the iwlegacy family and its 3945/4965 variants.

Important symbols/configuration:
- Base symbol: `IWLEGACY` (`tristate`), selecting `FW_LOADER`, `LEDS_TRIGGERS`, `MAC80211_LEDS`.
- Device symbols: `IWL4965` and `IWL3945`, both `tristate`, both depending on `PCI && MAC80211` and LED support.
- Debug options under the submenu:
  - `IWLEGACY_DEBUG` enables extensive debug logging and the runtime `debug_level` sysfs control.
  - `IWLEGACY_DEBUGFS` enables low-impact debugfs exposure, gated by `MAC80211_DEBUGFS`.

Dependencies:
- Tied to kernel Kconfig infrastructure and mac80211/LED subsystems.
- Drives the `Makefile` object selection and conditional debugfs/debug code compilation.

Integration role:
- Controls whether the 4965 driver is built, as built-in or module.
- Gates optional observability paths that `4965-rs.c` and other files conditionally compile against.

Risks:
- `IWLEGACY_DEBUG` materially increases module size and logging volume.
- Debugfs features only exist when both iwlegacy and mac80211 debugfs support are enabled; runtime tooling must not assume presence.

Study notes:
- The help text documents the firmware dependency and expected module names (`iwl4965`, `iwl3945`).
- For this subset, `CONFIG_IWLEGACY_DEBUGFS` directly affects extra objects in `Makefile` and debugfs code paths in `4965-rs.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlegacy/Makefile`
Purpose: build manifest for iwlegacy common code and the 3945/4965 device modules.

Important symbols/configuration:
- Base shared object: `obj-$(CONFIG_IWLEGACY) += iwlegacy.o`, with `common.o` always included and `debug.o` added under `CONFIG_IWLEGACY_DEBUGFS`.
- 4965 module: `obj-$(CONFIG_IWL4965) += iwl4965.o` built from `4965.o 4965-mac.o 4965-rs.o 4965-calib.o`, plus `4965-debug.o` when debugfs is enabled.
- 3945 module similarly assembled from its device-specific sources.

Dependencies:
- Directly driven by the Kconfig symbols in `Kconfig`.
- Assumes per-device objects are linked on top of the shared `iwlegacy.o` support layer.

Integration role:
- Shows the source-file partitioning for the 4965 driver: core device logic (`4965.o`), mac80211 glue (`4965-mac.o`), rate scaling (`4965-rs.o`), calibration (`4965-calib.o`), optional debugfs (`4965-debug.o`).

Risks:
- Conditional object inclusion means debugfs-visible code paths are split across build flags; missing symbols or feature assumptions can surface only in some configs.
- `iwlegacy-objs += $(iwlegacy-m)` suggests more common objects may be injected from outside this snippet; analysis should not assume the full link set from this file alone.

Study notes:
- This is the quickest source-level map of the 4965 driver’s compilation units.
- For the provided subset, it confirms `4965-rs.c` is a standalone compilation unit rather than inline support inside `4965.o`.
