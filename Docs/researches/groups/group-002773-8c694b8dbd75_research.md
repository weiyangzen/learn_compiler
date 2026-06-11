## `sources/bpf-next/drivers/net/wireless/broadcom/b43/main.c`
Purpose: this is the driver’s central control plane. It binds Broadcom 43xx wireless cores on BCMA/SSB/SDIO, exposes mac80211 callbacks, loads firmware/initvals, manages chip/PHY lifecycle, handles IRQ/workqueue paths, and programs shared memory/MMIO state for channels, beacons, keys, QoS, power save, and statistics.

Important symbols/configuration:
- Module params shape runtime behavior: `bad_frames_preempt`, `fwpostfix`, `hwpctl`, `nohwcrypt`, `hwtkip`, `qos`, `btcoex`, `verbose`, `pio`, `allhwsupport`.
- Static band/rate tables (`__b43_ratetable`, `b43_band_*`, channel tables) define exposed cfg80211 capabilities and are shared across devices.
- Low-level memory helpers (`b43_shm_{read,write}{16,32}`, `b43_ram_write`, `b43_hf_{read,write}`, `b43_tsf_{read,write}`) are the main ABI to on-chip SHM/RAM and firmware flags.
- Security path centers on `b43_key_write`, `b43_key_clear`, `rx_tkip_phase1_write`, and `b43_op_set_key`; QoS path on `b43_qos_*`; beacon/template path on `b43_write_beacon_template`, `b43_update_templates`.
- Lifecycle is split into attach/init/start/stop/exit/restart: `b43_wireless_core_attach`, `b43_wireless_core_init`, `b43_wireless_core_start`, `b43_wireless_core_stop`, `b43_wireless_core_exit`, `b43_chip_reset`.

Dependencies/integration:
- Depends heavily on mac80211/cfg80211 (`ieee80211_ops`, beacons, TX queues, channel/bss config), Linux firmware API, workqueues, IRQ APIs, and bus-specific BCMA/SSB/SDIO helpers.
- Integrates with internal b43 subsystems declared in included headers: PHY implementations, DMA/PIO engines, LED/debugfs/sysfs, xmit logic, and SDIO glue.
- Firmware selection is keyed by visible `core_rev` and `phy->type` in `b43_try_request_fw`; initvals and band-switch initvals are validated and pushed by `b43_write_initvals`.

Risks:
- Many hardware-quirk branches and TODO/FIXME markers indicate incomplete behavior, especially power save, PMQ/AP handling, Bluetooth coexistence disable, and some channel-width handling.
- Several tables and SHM offsets are firmware/ABI sensitive; mismatches can silently break rate, key, or beacon programming.
- AC-PHY support is wired through here, but visible PHY-side AC implementation is minimal, so successful attach does not imply feature-complete operation.
- Restart/error paths are aggressive: DMA fatal errors force PIO fallback and controller restart; firmware watchdog/debug IRQs can also restart.

Study notes:
- Read this file as layers: module/bus tables -> low-level MMIO/SHM helpers -> security/template/QoS helpers -> interrupt and periodic work -> mac80211 ops -> probe/remove.
- The most important state machine is `B43_STAT_UNINIT/INITIALIZED/STARTED` plus `wl->mutex` and `hardirq_lock`; many helpers assume the MAC is suspended or the device is initialized.
- Firmware loading and validation are central to bring-up; many later features branch on `dev->fw.opensource`, `dev->fw.pcm_request_failed`, and `dev->hwcrypto_enabled`.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/main.h`
Purpose: small public header for `main.c` exports and driver-wide helpers used by other b43 compilation units.

Important symbols/configuration:
- `b43_modparam_verbose` and `enum b43_verbosity` define logging levels and the build-dependent default (`DEBUG` builds default to debug verbosity, otherwise info).
- `PAD_BYTES` helpers are structure-padding macros for layout-sensitive structs elsewhere.
- Inline rate classifiers `b43_is_cck_rate` / `b43_is_ofdm_rate` are used to branch PHY/MAC programming.
- Declares exported control helpers: SHM/hostflags/TSF accessors, dummy transmission, core reset, controller restart, power-save bit flags, MAC suspend/enable/clock/frequency helpers, and firmware request/release helpers.

Dependencies/integration:
- Includes `b43.h` for core types/constants.
- Serves as the interface boundary from the central driver logic into PHY/common code and other subsystems that need reset, SHM, TSF, or firmware APIs.

Risks:
- This header exposes low-level routines with strong state assumptions not encoded in the signatures; callers must already know locking and device-state requirements.
- Power-save flags are bitwise and mutually constrained; misuse is only guarded by runtime warnings in `main.c`.

Study notes:
- Treat this file as the minimal API surface of `main.c`; if another file touches MAC/TSF/firmware state, it likely comes through one of these declarations.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_a.h`
Purpose: register map and table identifiers for the legacy OFDM/A-PHY path.

Important symbols/configuration:
- Defines A-PHY register addresses via `B43_PHY_OFDM(...)`, including baseband config, CRS thresholds, gain/clip controls, antenna diversity controls, TSSI/power-related registers, and OFDM table I/Q/data control registers.
- Table-selection macros (`B43_OFDMTAB`, `B43_OFDMTAB_*`) encode table number plus offset for AGC, gain, RSSI, noise scale, DAC/DC, and other opaque firmware-era tables.
- Exposes OFDM table access API: `b43_ofdmtab_read16/write16/read32/write32`.

Dependencies/integration:
- Builds on routing/register macros from `phy_common.h`.
- Intended for PHY-specific implementations that need symbolic access to OFDM/A-PHY registers and hardware tables.

Risks:
- Many names are marked `FIXME`/`TODO rename`, so semantic meaning is incomplete; consumers may depend on reverse-engineered behavior rather than authoritative documentation.
- These constants are hardware-ABI definitions; incorrect offsets or table IDs would directly corrupt PHY programming.

Study notes:
- This file is declarative, not behavioral. Its value is in grouping register semantics and table namespaces for later PHY code review.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ac.c`
Purpose: minimal 802.11ac PHY backend wiring into the generic PHY framework.

Important symbols/configuration:
- `b43_phy_ac_op_allocate` / `b43_phy_ac_op_free` allocate and release `struct b43_phy_ac`.
- `b43_phy_ac_op_maskset` implements generic PHY register mask/set by writing `B43_MMIO_PHY_CONTROL` then updating `B43_MMIO_PHY_DATA`.
- `b43_phy_ac_op_radio_read` / `..._write` use `B43_MMIO_RADIO24_CONTROL/DATA` for radio register access.
- `b43_phy_ac_op_get_default_chan` picks channel 11 on 2.4 GHz and 36 on 5 GHz.
- TX power hooks are stubs: `recalc_txpower` always returns `B43_TXPWR_RES_DONE`, `adjust_txpower` is empty.
- `b43_phyops_ac` publishes only a subset of PHY operations.

Dependencies/integration:
- Depends on `b43.h` and `phy_ac.h`, and is selected through `b43_phy_allocate()` in `phy_common.c` when `phy->type == B43_PHYTYPE_AC`.
- Its ops table is consumed by the generic PHY/common paths and by `main.c` lifecycle code.

Risks:
- Visible AC support is skeletal. Critical callbacks documented in `struct b43_phy_operations` such as `prepare_structs`, `init`, `software_rfkill`, `switch_analog`, and `switch_channel` are not supplied here, so full AC functionality must come from code not shown or is incomplete.
- TX power management is effectively disabled in this visible implementation.

Study notes:
- This file is best read as scaffolding: it proves AC-PHY is recognized by the framework, but not that AC devices are fully supported.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_ac.h`
Purpose: AC-PHY register definitions and the type declaration for AC-specific PHY private state.

Important symbols/configuration:
- Register constants cover baseband/band/table access (`B43_PHY_AC_BBCFG`, `B43_PHY_AC_BANDCTL`, `B43_PHY_AC_TABLE_*`), classifier control, bandwidth-related registers, RF control, and per-core clip-disable registers.
- Bit definitions like `B43_PHY_AC_BBCFG_RSTCCA`, `B43_PHY_AC_BANDCTL_5GHZ`, and `B43_PHY_AC_CLASSCTL_*` document intended control flags.
- `struct b43_phy_ac` is currently empty.
- Declares `extern const struct b43_phy_operations b43_phyops_ac`.

Dependencies/integration:
- Includes `phy_common.h` and plugs into the generic `struct b43_phy` union declared there.
- Used by `phy_ac.c` for the AC ops implementation.

Risks:
- Empty private state plus a short register list suggests early-stage or partial AC support.
- The register map is low-level and hardware-specific; missing semantic comments for many fields limits safe extension.

Study notes:
- Pair this file with `phy_ac.c`: the header shows the register surface area intended for future AC work, while the C file shows only a thin implementation currently wired up.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_common.c`
Purpose: generic PHY framework for b43. It selects the PHY backend, normalizes PHY/radio register access, manages reset/channel/RF state, and schedules TX power maintenance.

Important symbols/configuration:
- `b43_phy_allocate/free/init/exit` are the backend lifecycle entry points; backend selection is by `phy->type` and build-time `CONFIG_B43_PHY_*`.
- Register access wrappers (`b43_phy_*`, `b43_radio_*`) enforce MAC-suspended access discipline and PCI write-flush throttling via `writes_counter`.
- Lock helpers `b43_radio_lock/unlock` and `b43_phy_lock/unlock` coordinate with firmware/MAC state.
- Reset and tuning helpers: `b43_phy_put_into_reset`, `b43_phy_take_out_of_reset`, `b43_switch_channel`, `b43_software_rfkill`, `b43_phy_force_clock`.
- TX power path: `b43_phy_txpower_check`, `b43_phy_txpower_adjust_work`, `b43_phy_shm_tssi_read`.
- Generic analog switch helper: `b43_phyop_switch_analog_generic`.

Dependencies/integration:
- Depends on all visible PHY-family headers plus `b43.h`/`main.h`.
- Called extensively from `main.c` during attach/init/start/config, especially for backend selection, reset sequencing, RF kill, channel changes, and periodic maintenance.

Risks:
- Correctness relies on backend ops completeness; `b43_phy_init` directly calls required callbacks like `switch_analog`, `software_rfkill`, `init`, `switch_channel`.
- `b43_switch_channel` has a visible `FIXME` for 40 MHz channel cookie signaling, so channel-width-sensitive firmware state may be incomplete.
- Access wrappers rely on runtime discipline (`assert_mac_suspended`) rather than compile-time guarantees.

Study notes:
- This file is the abstraction layer between `main.c` and per-PHY implementations. Trace any PHY behavior through the ops table first, then through these wrappers.
- The MAC-suspend requirement is central: many register access bugs will surface only under debug builds via `dump_stack()`.

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/phy_common.h`
Purpose: shared PHY API and data model for all b43 PHY backends.

Important symbols/configuration:
- Register-routing macros (`B43_PHY_CCK/N/OFDM/EXTG`, `B43_PHYROUTE_*`) define how logical register numbers map onto hardware spaces.
- Version masks (`B43_PHYVER_*`) and `B43_MAX_WRITES_IN_ROW` support backend probing and PCI write throttling.
- Key enums: `b43_interference_mitigation`, antenna identifiers, `b43_txpwr_result`, and `b43_phy_txpower_check_flags`.
- `struct b43_phy_operations` is the core backend contract, spanning allocation/init, register I/O, radio control, channel switching, RX antenna, interference mitigation, TX power, and periodic work.
- `struct b43_phy` stores the active backend pointer, per-family private union, capability flags, mode/channel/version/radio metadata, TX power state, and debug lock flags.

Dependencies/integration:
- Used by `phy_common.c` and all PHY-family implementations; `main.c` also consumes fields such as `supports_2ghz`, `supports_5ghz`, `gmode`, `radio_on`, `desired_txpower`, and `channel`.
- The union includes visible private-state pointers for G/N/LP/HT/LCN/AC PHYs.

Risks:
- The ops contract marks many callbacks “must not be NULL”, but that is only documented here; violations are detected later at runtime.
- The shared `struct b43_phy` mixes hardware description, live state, and debug bookkeeping, so partial initialization can be fragile during probe/restart paths.

Study notes:
- This header is the architectural key to the PHY subsystem. Understanding `struct b43_phy_operations` and `struct b43_phy` makes the rest of the PHY code much easier to follow.
- Comments are unusually informative here and effectively define expected backend semantics and sleeping/locking assumptions.
