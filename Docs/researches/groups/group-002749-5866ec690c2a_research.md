## `sources/bpf-next/drivers/net/wireless/ath/ath5k/reset.c`
- Purpose: central ath5k hardware reset/power/clock bring-up path. `ath5k_hw_reset()` sequences wakeup, initvals, clock/PHY/PCU/DMA/queue init, EEPROM tuning, and TSF/beacon reset.
- Important symbols: `ath5k_hw_register_timeout()` polls MMIO flags; `ath5k_hw_init_core_clock()` derives `common->clockrate` and programs `AR5K_USEC*` timing/latency fields from band and `ah_bwmode`; `ath5k_hw_set_sleep_clock()` toggles 32 KHz sleep-clock mode using EEPROM crystal capability bits; `ath5k_hw_nic_reset()` and `ath5k_hw_wisoc_reset()` implement PCI/AHB reset flows; `ath5k_hw_set_power_mode()` drives `AR5K_SLEEP_CTL`/`AR5K_STA_ID1`; `ath5k_hw_nic_wakeup()` programs PLL/PHY mode for channel/bwmode.
- Dependencies: `ath5k.h`, `reg.h`, `debug.h`, Linux PCI/platform APIs, register bitfield macros like `AR5K_REG_WRITE_BITS`, EEPROM helpers, and downstream helpers such as `ath5k_hw_write_initvals()`, `ath5k_hw_phy_init()`, `ath5k_hw_pcu_init()`, `ath5k_hw_init_queues()`, `ath5k_hw_dma_init()`.
- Integration role: this is the transition point between abstract channel/opmode requests and concrete MAC/PHY register state. It also preserves selected runtime state across reset (`DCU_SEQNUM`, `TSF`, GPIO/LED state).
- Risks: many chipset/revision-specific magic constants and branchy paths (`AR5210/5211/5212`, RF variants, PCI vs AHB, half/quarter/turbo rates). Failure modes are mostly timeout-driven (`-EAGAIN`, `-EIO`) and can leave partially programmed hardware. Fast-channel change is opportunistic and silently falls back.
- Study notes: follow `ath5k_hw_reset()` top-down; map each branch to chipset families; note that EEPROM commit and post-initval tweaks are separate phases, and 32 KHz sleep clock is intentionally disabled by default due to stability comments.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/rfbuffer.h`
- Purpose: declarative RF-bank metadata for ath5k analog/RF programming. It defines how packed “RF buffer” banks map to logical RF control fields and provides default per-mode bank contents.
- Important symbols: `struct ath5k_ini_rfbuffer` holds bank/control-register/default values for A/B/G modes; `struct ath5k_rfb_field` describes bit length/offset/column in packed bank payloads; `struct ath5k_rf_reg` maps logical register indexes to bank fields; `enum ath5k_rf_regs_idx` is the common logical register namespace.
- Dependencies: consumed by RF init/tuning code elsewhere, plus register definitions in `reg.h`. The header itself is data-heavy and ABI-like for internal driver programming.
- Integration role: bridges chip-specific RF layouts (`rf_regs_*`) with common tuning code, letting later code update “logical” knobs such as `AR5K_RF_OB_2GHZ` or `AR5K_RF_XPD_SEL` without hardcoding bit offsets per chip.
- Risks: huge amount of literal packed data and bit positions; a single offset/value mistake would silently misprogram analog behavior. The duplicated `rfb_2317`/`rfb_2417` tables are explicitly temporary workarounds.
- Study notes: treat this as a hardware description table. First understand the three structs and the enum, then inspect one chipset family end-to-end (`rf_regs_5112[a]` plus `rfb_5112[a]`) before comparing variants.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/rfgain.h`
- Purpose: static RF gain initialization and gain-optimization ladder definitions for ath5k radios.
- Important symbols: `struct ath5k_ini_rfgain` maps `AR5K_RF_GAIN(n)` registers to per-band values; arrays `rfgain_5111`, `rfgain_5112`, `rfgain_2413`, `rfgain_2316`, `rfgain_5413`, `rfgain_2425` are 64-step tables. `struct ath5k_gain_opt_step` and `struct ath5k_gain_opt` describe runtime gain-adjust ladders; `rfgain_opt_5111` and `rfgain_opt_5112` encode parameter tuples and effective gain deltas.
- Dependencies: register macro `AR5K_RF_GAIN()`, runtime gain-calibration logic elsewhere, and RF logical register indexes from the broader ath5k RF code.
- Integration role: provides the lookup tables that reset/init and gain recalibration routines consume to seed RF gain state and walk dynamic attenuation adjustments.
- Risks: largely opaque hardware constants with minimal semantic labeling. The ladder parameters are positional and chip-specific, so misuse across chip families would be easy and hard to diagnose.
- Study notes: distinguish “initial tables” from “optimization ladders.” The macro `AR5K_GAIN_CHECK_ADJUST()` shows the expected runtime contract: compare measured gain window against current gain and step the ladder when out of range.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/rfkill.c`
- Purpose: ath5k hardware RF-kill GPIO handling.
- Important symbols: `ath5k_rfkill_disable()`/`ath5k_rfkill_enable()` drive the configured GPIO with EEPROM-defined polarity; `ath5k_rfkill_set_intr()` reprograms GPIO interrupt polarity based on current line level; `ath5k_is_rfkill_set()` samples the switch; `ath5k_tasklet_rfkill_toggle()` reports state through `wiphy_rfkill_set_hw_state()`.
- Dependencies: `ath5k.h`, GPIO helper methods (`ath5k_hw_set_gpio_*`, `ath5k_hw_get_gpio`), EEPROM capability fields `ee_rfkill_pin`, `ee_rfkill_pol`, and rfkill integration in cfg80211/wiphy.
- Integration role: small hardware shim between ath5k GPIOs and Linux rfkill state. `ath5k_rfkill_hw_start()` initializes from EEPROM and enables interrupt-driven updates; `ath5k_rfkill_hw_stop()` tears that down and forces radio-disabled LED behavior.
- Risks: comments note GPIO input reconfiguration can itself affect rfkill behavior, so the code intentionally avoids one obvious setup path. State depends on board EEPROM correctness.
- Study notes: polarity matters twice: when driving output and when deciding whether sampled input means “blocked.”

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/sysfs.c`
- Purpose: exposes ANI tuning/debug state through sysfs.
- Important symbols: macro families `SIMPLE_SHOW_STORE` and `SIMPLE_SHOW` generate `device_attribute`s bound to `struct ath5k_hw`; exported knobs cover `ani_mode`, noise immunity, spur immunity, firstep level, OFDM/CCK weak-signal detection, plus read-only maxima.
- Dependencies: Linux sysfs/device APIs, `ath5k.h`, `reg.h`, ANI helpers like `ath5k_ani_init()` and `ath5k_ani_set_*`.
- Integration role: debug/operator surface under sysfs group `"ani"`, created by `ath5k_sysfs_register()` and removed by `ath5k_sysfs_unregister()`.
- Risks: store handlers accept any integer parsed by `kstrtoint()` and defer validation to lower layers; no locking is visible here, so safety depends on called ANI routines.
- Study notes: this file is interface glue, not policy. The macros are worth expanding mentally once because they establish the common pattern for all attributes.

## `sources/bpf-next/drivers/net/wireless/ath/ath5k/trace.h`
- Purpose: tracepoint definitions for ath5k RX/TX/TX-complete events.
- Important symbols: `TRACE_EVENT(ath5k_rx)`, `TRACE_EVENT(ath5k_tx)`, `TRACE_EVENT(ath5k_tx_complete)` capture `struct ath5k_hw *`, skb address, queue number, and for completions status/RSSI/antenna. RX/TX tracepoints copy the full frame into a dynamic array.
- Dependencies: Linux tracepoint infrastructure, `CONFIG_ATH5K_TRACER`, forward declarations for `sk_buff`, `ath5k_txq`, `ath5k_tx_status`.
- Integration role: compile-time optional instrumentation; when tracing is disabled or under sparse/checker, `TRACE_EVENT` is stubbed to inline no-ops.
- Risks: copying full skb payloads into trace records can be expensive and may expose packet contents in traces. Include path/file macros must match the build rule.
- Study notes: note the pairing with `CFLAGS_trace.o := -I$(src)` style treatment elsewhere; this header is intended for generated trace code inclusion via `define_trace.h`.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/Kconfig`
- Purpose: Kconfig surface for ath6kl core and bus-specific drivers plus optional debugging/tracing/regdomain features.
- Important symbols/configuration: `ATH6KL` is the core tristate; `ATH6KL_SDIO` and `ATH6KL_USB` layer bus drivers on top; `ATH6KL_DEBUG` enables debug/debugfs support; `ATH6KL_TRACING` depends on `EVENT_TRACING`; `ATH6KL_REGDOMAIN` depends on `CFG80211_CERTIFICATION_ONUS`.
- Dependencies: Linux wireless config stack (`CFG80211`), MMC/USB, tracing, and regulatory certification gating.
- Integration role: controls which objects the ath6kl Makefile builds and which runtime capabilities are compiled in.
- Risks: regdomain override is deliberately guarded because it can alter firmware regulatory behavior; tracing/debug options add observability but also code/data surface.
- Study notes: the help text makes supported silicon boundaries explicit: AR6003/AR6004 only, not AR6001/AR6002.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/Makefile`
- Purpose: build composition for ath6kl core and transport modules.
- Important symbols/configuration: `ath6kl_core-y` aggregates protocol, cfg80211, recovery, and transport-common objects; conditional additions include `testmode.o` and `trace.o`; separate module targets `ath6kl_sdio.o` and `ath6kl_usb.o` pull in `sdio.o` and `usb.o`.
- Dependencies: `CONFIG_ATH6KL*`, `CONFIG_NL80211_TESTMODE`, `CONFIG_ATH6KL_TRACING`.
- Integration role: defines the object graph implied by `Kconfig`; `CFLAGS_trace.o := -I$(src)` is required so the tracing framework can find local `trace.h`.
- Risks: trace build relies on local include-path mutation; object ordering can matter for symbol resolution and init sequencing in kernel builds.
- Study notes: this is the quickest index of ath6kl subsystem boundaries: BMI/HIF/HTC/WMI/cfg80211/core/recovery.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/bmi.c`
- Purpose: implementation of the Bootloader Messaging Interface used before firmware handoff.
- Important symbols: `ath6kl_bmi_done()` closes the BMI window; `ath6kl_bmi_get_target_info()` handles old/new target-info formats using `TARGET_VERSION_SENTINAL`; memory/register accessors `ath6kl_bmi_read/write/reg_read/reg_write`; execution helpers `ath6kl_bmi_execute()`, `ath6kl_bmi_set_app_start()`; compressed-download helpers `ath6kl_bmi_lz_stream_start()`, `ath6kl_bmi_lz_data()`, `ath6kl_bmi_fast_download()`.
- Dependencies: `core.h`, `hif-ops.h`, `target.h`, `debug.h`, and HIF BMI transport methods `ath6kl_hif_bmi_write/read`.
- Integration role: boot-time control plane between host and target ROM/bootloader. `ath6kl_core_init()` uses it before WMI exists to identify the chip and download firmware.
- Risks: all commands are forbidden after `done_sent`; chunk sizing/alignment is manual. `ath6kl_bmi_write()` mutates `len_remain` when padding unaligned tails, which is subtle but intentional. USB and non-USB target-info read paths differ.
- Study notes: almost every function builds a command packet in `ar->bmi.cmd_buf`, writes it through HIF, and optionally reads a response. Understanding `max_data_size` vs `max_cmd_size` is key.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/bmi.h`
- Purpose: BMI protocol contract and public API.
- Important symbols: command IDs `BMI_*`, timeout `BMI_COMMUNICATION_TIMEOUT`, target identifiers `TARGET_TYPE_AR6003/AR6004`, packed `struct ath6kl_bmi_target_info`, convenience macros `ath6kl_bmi_write_hi32()` and `ath6kl_bmi_read_hi32()`, and all BMI function prototypes.
- Dependencies: host-interest addressing helpers (`ath6kl_get_hi_item_addr`, `HI_ITEM()`), endian helpers, and the implementation in `bmi.c`.
- Integration role: protocol specification embedded in source, used by the rest of ath6kl boot logic and likely by code that patches host-interest items.
- Risks: the comments define wire semantics that callers must obey exactly, especially “BMI only once during bootup” and mailbox/credit flow control. Macro helpers hide BMI calls inside statement expressions.
- Study notes: this header is unusually valuable as documentation; read it before `bmi.c` because it defines the intended request/response formats and lifecycle.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/cfg80211.c`
- Purpose: main cfg80211 integration layer for ath6kl, covering scan/connect/AP/key management/interface lifecycle/power management/WOW/suspend/resume.
- Important symbols/configuration: static rate/channel tables (`ath6kl_rates`, `ath6kl_2ghz_channels`, `ath6kl_5ghz_a_channels`); security translators `ath6kl_set_wpa_version()`, `ath6kl_set_auth_type()`, `ath6kl_set_cipher()`, `ath6kl_set_key_mgmt()`; state gate `ath6kl_cfg80211_ready()`; association IE filtering strips WPA/RSN from app IEs but preserves WPS flagging; `ath6kl_cfg80211_connect()`/`disconnect()` drive WMI connection commands and SME state; scan paths program probed SSIDs and app IEs; AP path uses `ath6kl_start_ap()`, `ath6kl_set_ies()`, RSN-capability override, and delayed key handling for firmware sequencing.
- Dependencies: extensive Linux wireless/core APIs plus ath6kl internals: WMI command layer, HIF suspend/resume, recovery, timers, workqueues, aggregation, multicast filter management, power-management state, and target stats.
- Integration role: translates nl80211/cfg80211 operations and events into ath6kl WMI requests and firmware events back into cfg80211 notifications. It also owns wiphy capability advertisement in `ath6kl_cfg80211_init()` and netdev/vif creation via `ath6kl_interface_add()`.
- Risks: this is highly stateful and concurrency-heavy. It mixes semaphores, wait queues, spinlocks, timers, and bitflags across connect/scan/suspend/recovery. Many firmware capability bits gate behavior, and incorrect sequencing can leave stale SME, scan, WOW, or AP-key state. Several code paths intentionally delay key or WOW programming until firmware reaches the right mode.
- Study notes: break it into subsystems: security translation, scan/sched-scan, connect/disconnect event plumbing, AP/GO mode, WOW/deepsleep/cutpower, vif lifecycle, and wiphy capability registration. `ath6kl_cfg80211_ops` is the roadmap of externally visible entry points.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/cfg80211.h`
- Purpose: public cfg80211-facing ath6kl declarations.
- Important symbols: `enum ath6kl_cfg_suspend_mode` defines the three suspend styles (`DEEPSLEEP`, `CUTPOWER`, `WOW`); prototypes cover vif creation/cleanup, event upcalls, suspend/resume, stop paths, and cfg80211 object lifecycle.
- Dependencies: ath6kl core types (`struct ath6kl`, `struct ath6kl_vif`, `enum wmi_phy_mode`, `enum network_type`).
- Integration role: interface boundary between cfg80211 implementation and the rest of ath6kl core/HIF/recovery code.
- Risks: small surface, but function semantics are stateful; callers must respect whether WMI/hardware are ready.
- Study notes: good quick reference for which cfg80211 routines are invoked cross-file from core/recovery paths.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/common.h`
- Purpose: shared ath6kl constants and small common type definitions.
- Important symbols: `ATH6KL_ABI_VERSION` is the explicit firmware/driver binary-interface version marker; max frame length formulas `WMI_MAX_TX_DATA_FRAME_LENGTH` and `WMI_MAX_AMSDU_RX_DATA_FRAME_LENGTH`; packed `struct ath6kl_llc_snap_hdr`; `enum ath6kl_crypto_type`; `ath6kl_printk()` and `ath6kl_buf_alloc()` declarations.
- Dependencies: Linux netdevice headers and WMI/HTC structure sizes from other headers.
- Integration role: low-level shared vocabulary for data-path sizing, crypto enums, and ABI expectations across ath6kl source.
- Risks: size macros embed protocol-header assumptions; if dependent struct layouts change, frame sizing logic elsewhere must stay consistent.
- Study notes: `ATH6KL_ABI_VERSION` is the strongest ABI/binary-tooling clue in this subset.

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/core.c`
- Purpose: ath6kl core module bootstrap/teardown and module-parameter handling.
- Important symbols/configuration: module params `debug_mask`, `suspend_mode`, `wow_mode`, `uart_debug`, `uart_rate`, `ath6kl_p2p`, `testmode`, `recovery_enable`, `heart_beat_poll`; `ath6kl_core_init()` sequences HTC attach, workqueue creation, BMI init, power-on, target-info fetch, firmware fetch, WMI init, buffer/cookie setup, hardware start, cfg80211/debugfs registration, initial `wlan%d` interface creation, and optional recovery setup; `ath6kl_core_create()` allocates and initializes the top-level `struct ath6kl`.
- Dependencies: `core.h`, Linux module infrastructure, BMI/HIF/HTC/WMI/cfg80211/debug/recovery helpers, and firmware-fetch/hardware-start routines defined elsewhere.
- Integration role: root orchestrator that converts a bus-probed device into a live ath6kl stack. Exported helpers `ath6kl_core_tx_complete()` and `ath6kl_core_rx_complete()` bridge bus/HIF completion into HTC.
- Risks: long failure-unwind chain with many owned resources; correctness depends on matching cleanup order. Several compatibility behaviors are firmware-version gated and silently force capability bits for older AR6004 firmware.
- Study notes: read `ath6kl_core_create()` for data-structure initialization, then `ath6kl_core_init()` for boot order. The module parameters materially affect suspend policy, P2P enablement, UART debug, and recovery behavior.
