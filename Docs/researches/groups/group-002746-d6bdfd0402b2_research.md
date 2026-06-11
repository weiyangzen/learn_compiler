## `sources/bpf-next/drivers/net/wireless/ath/ath5k/ath5k.h`
- Purpose: central ath5k driver contract. It defines chip IDs, register-access helpers, protocol/queue/rate enums, core state structs, capability flags, tuning constants, and nearly all cross-file function prototypes.
- Important symbols: `struct ath5k_hw` is the driver’s main runtime object, combining PCI/MMIO handles, mac80211 state, DMA descriptor pools, TX/RX queues, beacon state, ANI/calibration state, EEPROM-derived capabilities, TX power tables, and version-specific function pointers (`ah_setup_tx_desc`, `ah_proc_tx_desc`, `ah_proc_rx_desc`). `struct ath5k_txq`, `struct ath5k_tx_status`, `struct ath5k_rx_status`, `struct ath5k_capabilities`, `struct ath_bus_ops`, and the interrupt/queue/power/bandwidth enums are the other core interfaces.
- Dependencies/config: pulls in Linux PCI/MMIO/mac80211/cfg80211 types plus local `desc.h`, `eeprom.h`, `debug.h`, `ani.h`, and common Atheros definitions from `../ath.h`. AHB vs PCI register access is selected by `CONFIG_ATH5K_AHB`; big-endian descriptor swapping is selected by `__BIG_ENDIAN`; debug channel table sizing depends on `CHAN_DEBUG`.
- Integration role: every implementation file here depends on this header for hardware register access (`ath5k_hw_reg_read/write`, `AR5K_REG_*`), queue/rate/status layouts, and shared tunables such as retry counts, beacon intervals, calibration periods, and power defaults.
- Risks: very large monolithic header with many hardware magic values; several macros assume an in-scope variable named `ah` (`AR5K_TXPOWER_*`); `DECLARE_BITMAP(status, 4)` is paired with `ATH_STAT_RESET = 4`, so the logical bit count and named indices do not line up cleanly; hardware-tuning defaults are scattered as preprocessor constants, making behavior audit harder.
- Study notes: start from `struct ath5k_hw`, then trace its function pointers into `desc.c`, lifecycle into `attach.c`/`base.c`, and capabilities into `caps.c`. The header already reveals the driver architecture: MMIO helpers -> EEPROM/capability discovery -> DMA/descriptor engine -> mac80211 integration.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/attach.c`
- Purpose: low-level hardware attach/detach path. It identifies MAC/RF revisions, runs a POST, initializes EEPROM/capabilities/crypto, programs PCIe SERDES, and leaves the chip in a minimally usable state.
- Important symbols: `ath5k_hw_post()` does register write/readback self-tests on `AR5K_STA_ID0` and `AR5K_PHY(8)` using variable and fixed patterns. `ath5k_hw_init()` sets driver defaults, derives `ah_version` from `ah_mac_srev`, picks descriptor ops, wakes the NIC, identifies RF silicon, rejects unsupported chips, initializes EEPROM/capabilities, enables crypto features, resets MAC/BSSID defaults, and initializes gain/NF/LED state. `ath5k_hw_deinit()` marks hardware invalid and frees EEPROM/RF-bank state.
- Dependencies/config: depends on `ath5k_hw_read_srev`, `ath5k_hw_nic_wakeup`, `ath5k_hw_radio_revision`, `ath5k_eeprom_init`, `ath5k_hw_set_capabilities`, and register definitions from `reg.h`. PCIe-specific SERDES programming is gated by `pci_is_pcie(pdev)` and AR5212-class hardware.
- Integration role: this is the hardware discovery phase called from `ath5k_init_ah()` in `base.c`; it populates the version/capability/function-pointer fields that later runtime paths rely on.
- Risks: chip/radio identification is heuristic-heavy and mixes MAC/PHY/RF revision fallbacks; POST and SERDES programming use hard-coded magic values; unsupported-device gating is broad (`AR5416`..before `AR2425`) and easy to regress when adding chips; deinit assumes interrupts are already down.
- Study notes: the radio-identification switch is the most important logic here. It explains how later code decides between 2-word vs 4-word descriptors, single-chip vs split radio, and feature availability.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/base.c`
- Purpose: main driver runtime. It owns mac80211 registration, band/rate/channel exposure, DMA buffer lifecycle, TX/RX processing, beacon handling, interrupts, resets, calibration, and start/stop flows.
- Important symbols/configuration: module params `nohwcrypt`, `fastchanswitch`, and `no_hw_rfkill_switch`; static rate table `ath5k_rates`; channel setup helpers (`ath5k_setup_channels`, `ath5k_setup_bands`, `ath5k_setup_rate_idx`); DMA descriptor/buffer management (`ath5k_desc_alloc`, `ath5k_rxbuf_setup`, `ath5k_txbuf_setup`); RX/TX tasklets; beacon helpers (`ath5k_beacon_*`); IRQ handler `ath5k_intr`; lifecycle functions `ath5k_init_ah`, `ath5k_start`, `ath5k_stop`, `ath5k_reset`, `ath5k_deinit_ah`.
- Dependencies: tightly coupled to mac80211/cfg80211 (`ieee80211_*`, `wiphy`, vif iteration, tx status/rates), DMA APIs, IRQ/tasklet/workqueue APIs, Atheros common/regulatory helpers from `../ath.h` and `../regd.h`, and version-specific descriptor callbacks from `desc.c`.
- Integration role: this is the operational glue between Linux wireless stack and hardware-specific ath5k routines. `attach.c` prepares `ah`; `base.c` turns it into a live `ieee80211_hw` device and handles all steady-state traffic and resets.
- Risks: concurrency is complex across mutexes, spinlocks, tasklets, IRQ, and delayed work; `ath5k_start()` sets `ATH_STAT_STARTED` and queues `tx_complete_work` even if reset/startup failed; `ath5k_txbuf_setup()` appears to fill MRR series from `bf->rates[0..2]` even though series 0 is already programmed in the main descriptor, so retry-series indexing deserves verification; timestamp extension comment explicitly admits RX TSF extension may happen too late for 15-bit timestamps; many reset/beacon paths depend on hardware-specific timing and “magic” thresholds.
- Study notes: read in this order: `ath5k_init_ah()` -> `ath5k_init()` -> `ath5k_start()`/`ath5k_reset()` -> IRQ/tasklets -> TX/RX buffer helpers. That exposes the full control-flow from probe to packet completion.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/base.h`
- Purpose: small shared header for base-layer data structures and public entry points.
- Important symbols: `struct ath5k_buf` wraps a DMA descriptor, skb, DMA addresses, and cached retry table; `struct ath5k_vif` stores per-interface association/opmode/beacon buffer state; `struct ath5k_vif_iter_data` is the accumulator used while scanning active interfaces. It also declares the main runtime APIs such as `ath5k_start`, `ath5k_stop`, `ath5k_tx_queue`, `ath5k_beacon_config`, `ath5k_init_ah`, and `ath5k_deinit_ah`.
- Dependencies: forward-declares mac80211, cfg80211, and ath5k types so `base.c`/`debug.c` can share structures without pulling full headers everywhere.
- Integration role: exposes the “driver core” surface used across this ath5k subset, especially vif/beacon/queue management and init/deinit entry points.
- Risks: both helper macros are suspiciously written against `ah` instead of the macro parameter (`ath5k_hw_hasbssidmask(_ah)` and `ath5k_hw_hasveol(_ah)`), creating an implicit dependency on a local variable named `ah` and making the macros unsafe outside that pattern.
- Study notes: this file is useful as an index of the runtime entry points and per-buffer/per-vif state that `base.c` manipulates.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/caps.c`
- Purpose: translates EEPROM header bits and chip version into usable software capability flags and frequency ranges; also exposes a narrow PSPOLL capability hook.
- Important symbols: `ath5k_hw_set_capabilities()` fills `ah->ah_capabilities` with supported PHY modes, 2 GHz/5 GHz ranges, TX queue count, PHY error counter support, and MRR support. `ath5k_hw_enable_pspoll()` / `ath5k_hw_disable_pspoll()` only implement AR5210 behavior via `AR5K_STA_ID1` bits.
- Dependencies: consumes EEPROM fields already loaded into `cap_eeprom`, chip version/radio revision from `ath5k_hw`, and regulatory helper `ath_is_49ghz_allowed()` from `../regd.h`.
- Integration role: called during attach after EEPROM init; its outputs drive later band setup in `base.c` and determine runtime features like queue count and multi-rate retry.
- Risks: capability inference is partly heuristic and partly EEPROM-driven; the 2 GHz override path depends on `cap_needs_2GHz_ovr` being set elsewhere; PSPOLL helpers ignore `bssid` and `assoc_id` arguments and simply return `-EIO` on non-5210 devices.
- Study notes: this is the bridge between raw EEPROM policy and the band/rate tables later exposed to cfg80211/mac80211.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/debug.c`
- Purpose: debugfs and debug instrumentation for live ath5k devices.
- Important symbols/configuration: module param `ath5k_debug`; debugfs handlers for `debug`, `registers`, `beacon`, `reset`, `antenna`, `misc`, `eeprom`, `frameerrors`, `ani`, `queue`, and `32khz_clock`; `ath5k_debug_init_device()` creates the debugfs tree; `ath5k_debug_dump_bands()`, `ath5k_debug_printrxbuffs()`, and `ath5k_debug_printtxbuf()` provide internal logging helpers.
- Dependencies: depends on `CONFIG_ATH5K_DEBUG` support from `debug.h`, live register access from `ath5k_hw_reg_read/write`, ANI APIs, vif/queue state from `base.h`, and Linux `debugfs`, `seq_file`, and VM allocation helpers.
- Integration role: optional observability/control layer. It exposes raw register/EEPROM/queue/ANI state and can trigger actions like reset, antenna mode changes, queue stop/start, or direct beacon enable/disable.
- Risks: many debugfs writes directly modify live hardware or driver state with little coordination; EEPROM dumping reads the entire device EEPROM into memory and trusts size registers after only a simple upper bound check; register and queue dumps can perturb timing-sensitive paths if used heavily.
- Study notes: the file is a practical map of what maintainers considered important to inspect at runtime: beacon timers, descriptor rings, ANI counters, RX filters, and queue occupancy.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/debug.h`
- Purpose: compile-time wrapper for ath5k debugging support.
- Important symbols: `enum ath5k_debug_level` defines feature-specific logging classes; `struct ath5k_dbg_info` stores the active bitmask; `ATH5K_DBG` and `ATH5K_DBG_UNLIMIT` expand to rate-limited/unlimited printk wrappers under `CONFIG_ATH5K_DEBUG`, and to no-op inline stubs otherwise.
- Dependencies: uses `ATH5K_PRINTK` from `ath5k.h` and `net_ratelimit()`. The implementation side is in `debug.c`.
- Integration role: lets runtime code sprinkle debug calls without carrying `#ifdef` clutter. Base, attach, descriptor, and calibration paths all use these macros.
- Risks: debug enablement changes timing and printk volume in sensitive paths like IRQ/reset/beacon handling; the “all” level is `0xffffffff`, so careless toggling can flood logs.
- Study notes: useful for mapping log categories to subsystems before reading the larger source files.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/desc.c`
- Purpose: version-specific DMA descriptor programming and completion parsing for AR5210/5211 vs AR5212-class hardware.
- Important symbols: `ath5k_hw_setup_2word_tx_desc()` and `ath5k_hw_setup_4word_tx_desc()` build TX control descriptors; both explicitly reject zero retry counts and zero rates because zero rate can make hardware emit continuous noise. `ath5k_hw_setup_mrr_tx_desc()` fills AR5212 retry series 1..3. `ath5k_hw_proc_2word_tx_status()` / `ath5k_hw_proc_4word_tx_status()` extract transmit completion state into `struct ath5k_tx_status`. `ath5k_hw_setup_rx_desc()` initializes RX descriptors, and `ath5k_hw_proc_5210_rx_status()` / `ath5k_hw_proc_5212_rx_status()` decode RX completions. `ath5k_hw_init_desc_functions()` binds the correct function pointers into `struct ath5k_hw`.
- Dependencies: relies on the packed ABI definitions in `desc.h`, register field helpers from `ath5k.h`, and hardware-version fields initialized earlier in attach.
- Integration role: this is the hardware ABI layer that `base.c` uses indirectly via function pointers while staying mostly chip-version agnostic.
- Risks: heavy dependence on correct bitfield constants and subtle chip-version differences; TX setup subtracts software-added padding before writing frame length, so mismatch with `base.c` padding rules would corrupt DMA semantics; MRR setup returning `1` for AR5212 success is unusual and worth remembering when auditing callers.
- Study notes: this file is best read alongside `desc.h`; together they define the descriptor ABI and the software/hardware contract for every RX/TX operation.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/desc.h`
- Purpose: packed descriptor ABI for ath5k DMA rings.
- Important symbols: packed/aligned structs for RX control/status, 2-word TX control, 4-word TX control, common TX status, versioned TX descriptors, common RX descriptors, and top-level `struct ath5k_desc`. It also defines all descriptor field masks/shifts, RX PHY error codes, and software descriptor flags (`AR5K_RXDESC_INTREQ`, `AR5K_TXDESC_*`).
- Dependencies: this header is consumed by `ath5k.h`, `base.c`, `debug.c`, and `desc.c`. The bit masks are hardware-facing and effectively part of the device ABI.
- Integration role: the entire DMA engine depends on these exact layouts. Software fills `ds_link`, `ds_data`, and versioned control words; hardware writes back status words that `desc.c` later interprets.
- Risks: several macros are not pure constants and reference `ah` in the macro body (`AR5K_2W_TX_DESC_CTL0_ANT_MODE_XMIT`, `AR5K_2W_TX_DESC_CTL1_ENC_KEY_IDX`), so misuse outside the expected context can silently fail; ABI breakage here would be catastrophic because structs are marked `__packed __aligned(4)` for MMIO/DMA compatibility.
- Study notes: if you want to understand what the hardware sees, this is the authoritative file. Read the masks first, then the composite descriptor structs, then the parsing logic in `desc.c`.
