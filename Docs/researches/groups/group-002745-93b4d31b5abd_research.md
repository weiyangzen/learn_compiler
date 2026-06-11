## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wmi.h`
Purpose: central ABI header for ath12k’s WMI control plane. It defines firmware-visible command/event layouts, TLV tags, service bits, parameter IDs, capability bitmaps, host-side argument structs, and the public WMI helper prototypes used by the rest of the driver.

Important symbols/configuration:
- Naming convention is explicit: `_cmd`/`_event` are on-wire FW ABI, `_arg` is host-only, `_params` is embedded payload.
- ABI-critical primitives: `struct wmi_cmd_hdr`, `struct wmi_tlv`, `__packed` structs, pervasive `__le32`, and custom signed little-endian `a_sle32`.
- Major enum namespaces:
  - `wmi_cmd_group`, `wmi_tlv_cmd_id`, `wmi_tlv_event_id`
  - `wmi_tlv_tag` for TLV discriminators
  - `wmi_tlv_service` for FW feature discovery
  - parameter enums for `pdev`, `vdev`, `peer`, scan, TWT, WoW, MLO, regulatory, spectral, stats.
- Capability/data-path structures: service ready events, MAC/PHY caps, regulatory caps, resource config, peer assoc, scan requests, WoW patterns/events, MLO link-control, TPC stats, RSSI dBm conversion info.
- Exported APIs at bottom cover the full lifecycle: init/service-ready, vdev/peer ops, scan, power save, WoW, offloads, TWT, spectral, regulatory, MLO, stats.

Dependencies:
- Kernel WLAN types from `mac80211.h`.
- ath12k-local transport/common definitions from `htc.h` and `cmn_defs.h`.
- Consumers depend on exact enum values and packed layout matching firmware.

Integration role:
- This is the contract layer between host driver code and firmware.
- `wow.c` directly uses WoW enums/limits (`WOW_*`, `WMI_VDEV_TYPE_*`, `wmi_pno_scan_req_arg`, `wmi_hw_data_filter_arg`, keepalive and offload definitions).
- The prototypes define the callable WMI surface for nearly every ath12k feature.

Risks:
- Very high ABI fragility: numeric IDs, TLV tags, and packed field order must stay synchronized with firmware.
- Mixed auto-incremented IDs plus hard-coded numeric holes make extension error-prone.
- Duplicate-looking MLO flag macro block appears twice with slightly different names (`LOGICAL_LINK_IDX_VALID` vs `LINK_ID_VALID` nearby), worth checking for accidental drift.
- Some legacy typos are part of ABI-facing names (`..._SHIT`), so cleanup is nontrivial.
- Host-only and FW-visible structs are adjacent; confusing them would silently corrupt messages.

Study notes:
- Read this as several subdomains: service discovery/init, vdev/peer setup, scan, WoW/offloads, regulatory, spectral/stats, MLO.
- Start from `wmi_service_ready_event`/`wmi_service_ready_ext*` to understand capability negotiation, then trace command structs used by the bottom-of-file function prototypes.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wow.c`
Purpose: implements ath12k Wake-on-Wireless suspend/resume handling, including wake event programming, packet-pattern translation, preferred network offload, ARP/NS offload, GTK rekey offload, keepalive, and HIF suspend/resume sequencing.

Important symbols/configuration:
- `ath12k_wowlan_support` advertises cfg80211 WoWLAN capabilities; limits are sourced from `wmi.h` (`WOW_MIN_PATTERN_SIZE`, `WOW_MAX_PATTERN_SIZE`, `WOW_MAX_PKT_OFFSET`).
- `ath12k_wow_enable()` retries FW suspend up to `ATH12K_WOW_RETRY_NUM`, waiting on `ab->htc_suspend`.
- `ath12k_wow_wakeup()` sends host wake indication and waits on `ab->wow.wakeup_completed`.
- `ath12k_wow_convert_8023_to_80211()` rewrites userspace Ethernet WoW patterns into 802.11-native offsets/masks when RX decapsulation mode is native Wi-Fi.
- `ath12k_wow_pno_check_and_convert()` maps cfg80211 scheduled-scan requests into `wmi_pno_scan_req_arg`.
- Suspend/resume entry points: `ath12k_wow_op_suspend()`, `ath12k_wow_op_resume()`, `ath12k_wow_op_set_wakeup()`, `ath12k_wow_init()`.

Dependencies:
- Linux networking/IPv6 address APIs: `inetdevice.h`, `if_inet6.h`, `addrconf.h`, `ipv6.h`.
- ath12k subsystems: `mac.h`, `core.h`, `hif.h`, `debug.h`, `wmi.h`, `wow.h`.
- cfg80211/mac80211 WoWLAN request structures and net-detect semantics.

Integration role:
- Bridges cfg80211/mac80211 suspend requests into firmware WMI commands.
- Programs per-vdev WoW wake sources, NLO/PNO, ARP+NS offload, GTK rekey offload, keepalives, and RX hardware filtering before HIF suspend.
- On resume, unwinds offloads and wake state before restoring normal operation.

Risks:
- Suspend error unwinding is partial: cleanup re-removes wakeups, but some earlier actions may already have reached firmware.
- Most loops only act on default links (`deflink`), so multi-link handling is intentionally conservative.
- Uses `ath12k_ah_to_ar(ah, 0)` in suspend/resume ops, so the WoW path is anchored to radio 0 in this file.
- PNO setup warns on invalid plan count but does not fail immediately in that branch.
- Pattern conversion is offset-sensitive and easy to break if header assumptions change.

Study notes:
- Follow the suspend sequence in order: cleanup old state -> program wakeups -> protocol offloads -> drain TX -> set HW filter -> keepalive -> WoW enable -> IRQ disable -> HIF suspend.
- Resume reverses that ordering and escalates failures to restart state management.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wow.h`
Purpose: small interface/header for ath12k WoW support, defining retry/pattern limits, runtime WoW state, packet-pattern storage, RFC1042 header layout, and PM-gated function declarations.

Important symbols/configuration:
- Constants: `ATH12K_WOW_RETRY_NUM`, `ATH12K_WOW_RETRY_WAIT_MS`, `ATH12K_WOW_PATTERNS`.
- `struct ath12k_wow` holds per-device WoW state exposed to `wiphy`.
- `struct ath12k_pkt_pattern` is the intermediate pattern+mask format used during Ethernet-to-802.11 conversion.
- `struct rfc1042_hdr` is packed and used in pattern translation.
- `#ifdef CONFIG_PM` provides real declarations; otherwise stubs collapse WoW init/enable/wakeup to no-ops.

Dependencies:
- Pulls `WOW_MAX_PATTERN_SIZE` from `wmi.h` implicitly through include ordering in consumers.
- Expects `struct ath12k` and `struct ieee80211_hw` from other ath12k/mac80211 headers.

Integration role:
- Public interface consumed by ath12k PM/mac80211 glue.
- Encapsulates the minimum shared state used by `wow.c` and higher-level suspend/resume registration.

Risks:
- Pattern buffer sizes are tightly coupled to firmware WMI constants.
- Non-PM builds silently stub most behavior; callers must tolerate successful no-op semantics.

Study notes:
- Pair this with `wow.c`; the header is intentionally thin and mostly documents the operational surface.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/Kconfig`
Purpose: Kconfig entrypoint for the ath5k driver and its optional debug/tracing/bus/testing features.

Important symbols/configuration:
- `ATH5K`: main tristate driver, depends on `(PCI || ATH25) && MAC80211`, selects `ATH_COMMON`, LED integration, and bus-specific suboptions.
- `ATH5K_DEBUG`: enables debugfs-oriented debugging support.
- `ATH5K_TRACER`: tracepoint support, gated by `EVENT_TRACING`.
- `ATH5K_AHB` and `ATH5K_PCI`: split bus backends depending on platform family.
- `ATH5K_TEST_CHANNELS`: enables non-standard channels, gated by `CFG80211_CERTIFICATION_ONUS`.

Dependencies:
- Relies on kernel config symbols for bus/platform, mac80211, LEDS, tracing, and certification mode.

Integration role:
- Determines which source files in the ath5k build are included and whether debug/tracing/testing paths are compiled.

Risks:
- `ATH5K_TEST_CHANNELS` explicitly weakens regulatory conservatism for research use.
- Bus backend selection is mutually shaped by `ATH25`; wrong config can exclude needed platform support.

Study notes:
- Read alongside the Makefile to map config symbols to compiled objects.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/Makefile`
Purpose: build manifest for ath5k, assembling the core driver and conditionally adding debug/AHB/PCI objects.

Important symbols/configuration:
- Core object list: `caps.o`, `initvals.o`, `eeprom.o`, `gpio.o`, `desc.o`, `dma.o`, `qcu.o`, `pcu.o`, `phy.o`, `reset.o`, `attach.o`, `base.o`, `led.o`, `rfkill.o`, `ani.o`, `sysfs.o`, `mac80211-ops.o`.
- Conditional objects:
  - `debug.o` via `CONFIG_ATH5K_DEBUG`
  - `ahb.o` via `CONFIG_ATH5K_AHB`
  - `pci.o` via `CONFIG_ATH5K_PCI`
- `CFLAGS_base.o += -I$(src)` gives `base.o` an explicit include path adjustment.
- Final linkage: `obj-$(CONFIG_ATH5K) += ath5k.o`.

Dependencies:
- Bound directly to the Kconfig symbols in the sibling `Kconfig`.

Integration role:
- Defines which transport/backend code is present in a given kernel build and ensures ANI is always part of ath5k core.

Risks:
- `base.o`’s special include path suggests include-path sensitivity; refactors around local headers should preserve this.
- Bus support is not abstractly auto-detected; it is compile-time selected.

Study notes:
- This is the quickest inventory of ath5k’s internal module split.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ahb.c`
Purpose: AHB/platform-bus backend for ath5k on AR231x/ATH25-style SoCs, handling board-config EEPROM/MAC access, MMIO setup, WMAC enablement, and platform driver registration.

Important symbols/configuration:
- Bus ops:
  - `ath5k_ahb_read_cachesize()`
  - `ath5k_ahb_eeprom_read()`
  - `ath5k_ahb_eeprom_read_mac()`
  - aggregated in `ath_ahb_bus_ops`.
- Probe/remove:
  - `ath_ahb_probe()` allocates `ieee80211_hw`, maps registers, gets IRQ, enables SoC WMAC access, and calls `ath5k_init_ah()`.
  - `ath_ahb_remove()` disables WMAC access, deinitializes hardware, unmaps IO, frees hw.
- `ath5k_hw_read_srev()` reads the MAC revision/device ID from platform data.

Dependencies:
- Platform data from `ath25_platform.h` via `struct ar231x_board_config`.
- Core ath5k pieces: `ath5k.h`, `debug.h`, `base.h`, `reg.h`.
- Linux platform bus, IO resource, MMIO, and mac80211 allocation APIs.

Integration role:
- Supplies the bus-specific `ath_bus_ops` implementation so the common ath5k core can read EEPROM/MAC data and initialize hardware on AHB-attached SoCs.

Risks:
- EEPROM bounds handling is delicate: `off` is applied as `u16` indexing and compared against a byte-end pointer; this is easy to misread and deserves scrutiny for edge conditions.
- Manual `ioremap`/`iounmap` and multi-step probe cleanup are correctable but non-devm and error-path sensitive.
- Hardware enable/disable logic branches on `bcfg->devid` and platform device ID; wrong platform data would misconfigure WMAC access.

Study notes:
- Good file to read after `Kconfig`/`Makefile`: it shows how `CONFIG_ATH5K_AHB` concretely plugs into ath5k core init.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ani.c`
Purpose: implements ath5k Adaptive Noise Immunity (ANI): parameter tuning, PHY-error accounting, interrupt/tasklet-driven calibration, and optional debug counter dumping.

Important symbols/configuration:
- Tuning primitives:
  - `ath5k_ani_set_noise_immunity_level()`
  - `ath5k_ani_set_spur_immunity_level()`
  - `ath5k_ani_set_firstep_level()`
  - `ath5k_ani_set_ofdm_weak_signal_detection()`
  - `ath5k_ani_set_cck_weak_signal_detection()`
- Main algorithm:
  - `ath5k_ani_raise_immunity()` and `ath5k_ani_lower_immunity()`
  - `ath5k_hw_ani_get_listen_time()`
  - `ath5k_ani_save_and_clear_phy_errors()`
  - `ath5k_ani_calibration()`
- Event ingestion:
  - `ath5k_ani_mib_intr()` for hardware PHY-error counter overflow interrupts
  - `ath5k_ani_phy_error_report()` fallback for older chips without counters.
- Initialization path:
  - `ath5k_ani_init()` configures initial levels and enables/disables PHY error counting or RX PHYERR filtering depending on hardware/mode.

Dependencies:
- Hardware register programming through `reg.h` macros and ath5k register helpers.
- State from `struct ath5k_hw`, including opmode, current band, channel, ANI state, and EWMA beacon RSSI.
- Cycle counter helpers via common ath infrastructure.

Integration role:
- Provides dynamic RF sensitivity management inside ath5k runtime, balancing interference rejection and weak-signal reception.
- Hooks into interrupt/tasklet and periodic calibration paths rather than acting as a standalone feature.

Risks:
- Hardware-specific threshold tables are intentionally sparse and partly inherited from older HAL behavior; comments admit uncertainty.
- Behavior depends strongly on beacon RSSI and opmode; tuning regressions would be hard to diagnose.
- Uses both interrupt-context fast paths and deferred tasklet calibration, so counter reset/order matters.
- Older hardware path counts PHY errors frame-by-frame, which changes load/behavior compared with counter-based hardware.

Study notes:
- Read with `ani.h`; the file is structured cleanly into parameter control, algorithm, interrupt handling, init, and debug.
- The key design idea is “raise immunity on excessive OFDM/CCK timing errors, lower it after sustained quiet listen time.”

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ani.h`
Purpose: public ath5k ANI definitions: thresholds, modes, state struct, and function declarations.

Important symbols/configuration:
- Threshold constants:
  - listen period and OFDM/CCK high/low triggers
  - RSSI high/low thresholds
  - max firstep/noise immunity levels.
- `enum ath5k_ani_mode`: off, manual-low, manual-high, auto.
- `struct ath5k_ani_state`: current tuning state plus running/last/summed counters for listen time and PHY errors.

Dependencies:
- Includes shared ath common definitions through `../ath.h`.
- Forward-declares `enum ath5k_phy_error_code`.

Integration role:
- Shared contract between ath5k core and `ani.c`; `struct ath5k_hw` embeds this state and higher layers call the declared entry points.

Risks:
- Thresholds are compile-time constants; changes affect algorithm behavior globally.
- The state struct mixes live control state and debug/statistics, so consumers should distinguish them carefully.

Study notes:
- This header is the compact map of the ANI subsystem: if reading `ani.c`, keep these thresholds and mode semantics nearby.
