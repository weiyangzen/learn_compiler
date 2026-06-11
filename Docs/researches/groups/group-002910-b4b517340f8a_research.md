## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_mac80211.c`
- Purpose: mac80211/cfg80211 glue for the RSI WLAN device. It advertises bands/rates/interface combinations, translates mac80211 ops into firmware-management helpers, and feeds TX/RX status between firmware-facing code and the kernel wireless stack.
- Important symbols/config: `rsi_2ghz_channels`, `rsi_5ghz_channels`, `rsi_rates`, `rsi_mcsrates`, `rsi_iface_limits`/`rsi_iface_combinations`, and the exported lifecycle hooks `rsi_mac80211_attach()`, `rsi_mac80211_detach()`, `rsi_mac80211_rfkill_exit()`, `rsi_indicate_tx_status()`, `rsi_indicate_pkt_to_os()`, `rsi_roc_timeout()`.
- Integration role: central `struct ieee80211_ops mac80211_ops` implementation. Most operations defer to firmware helpers in `rsi_91x_mgmt.c` and PS helpers in `rsi_91x_ps.c`: scans, VAP add/remove, channel changes, key install, AMPDU, PS, ROC, WoWLAN, antenna, and regulatory notification.
- Dependencies: heavy use of `struct rsi_common`/`struct rsi_hw` state from `rsi_main.h`; external helpers like `rsi_core_xmit`, `rsi_set_vap_capabilities`, `rsi_inform_bss_status`, `rsi_band_check`, `rsi_set_channel`, `rsi_send_rx_filter_frame`, `rsi_send_block_unblock_frame`, `rsi_enable_ps`, `rsi_disable_ps`, `rsi_conf_uapsd`.
- Risks: shared state is mutex-heavy and spans scan/PS/channel/association state; races are plausible around `bgscan_en`, `hw_data_qs_blocked`, `mac_ops_resumed`, and reconnect/resume paths. `rsi_mac80211_conf_tx()` treats queue IDs as bitmap values (`uapsd_bitmap |= idx`), which is fragile because queue enums are ordinal, not explicit bit constants.
- Study notes: trace `add_interface` -> `rsi_set_vap_capabilities`, `bss_info_changed` -> `rsi_inform_bss_status`, and `config` -> `rsi_channel_change`/`rsi_config_power` for the main control flow. `rsi_fill_rx_status()` is the key RX metadata normalization point, including IV/MMIC stripping assumptions.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_main.c`
- Purpose: core driver bootstrap/teardown and generic RX/TX-thread plumbing shared by SDIO/USB transports.
- Important symbols/config: global debug mask `rsi_zone_enabled`, logger `rsi_dbg()`, version printer `rsi_print_version()`, RX demux entry `rsi_read_pkt()`, constructor/destructor `rsi_91x_init()`/`rsi_91x_deinit()`, and the TX scheduler thread `rsi_tx_scheduler_thread()`.
- Integration role: allocates `struct rsi_hw` plus `struct rsi_common`, initializes queues/locks/timers/completions, chooses `coex_mode` from `oper_mode`, optionally attaches coexistence support, and exposes common packet parsing to transport-specific RX threads.
- Dependencies: transport code sets `adapter->host_intf_ops`; RX path calls `rsi_mgmt_pkt_recv()`, `rsi_indicate_pkt_to_os()`, and optional BT/coex handlers; TX scheduler calls `rsi_core_qos_processor()` when `init_done` is true.
- Risks: `rsi_read_pkt()` trusts firmware-provided frame descriptors for queue/length/offset parsing; malformed lengths can still push execution into the `fail` path after partial processing. Device teardown frees `adapter->rsi_dev` and `adapter` directly, so ownership must stay consistent across bus drivers.
- Study notes: this file is the best place to understand object lifetime and the transport-neutral receive framing model.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_mgmt.c`
- Purpose: firmware management/control plane. It builds and queues management frames, owns the WLAN firmware-init FSM, and converts mac80211-side events into firmware protocol messages.
- Important symbols/config: static boot parameter blobs (`boot_params_20/40`, `boot_params_9116_20/40`), rate table helper `mcs[]`, defaults in `rsi_set_default_parameters()`, and major request builders like `rsi_load_radio_caps()`, `rsi_set_vap_capabilities()`, `rsi_hal_load_key()`, `rsi_send_auto_rate_request()`, `rsi_send_block_unblock_frame()`, `rsi_send_bgscan_*()`.
- Integration role: `rsi_mgmt_pkt_recv()` is the inbound dispatcher; `rsi_handle_card_ready()` and `rsi_handle_ta_confirm_type()` advance the init FSM from card-ready through EEPROM/boot params/reset/radio caps/BB-RF programming into `rsi_mac80211_attach()`. Runtime control also flows through here for channel/rate/power/PS/WoWLAN/background scan.
- Dependencies: uses firmware protocol structs and constants from `rsi_mgmt.h`, shared state from `rsi_main.h`, boot layout from `rsi_boot_params.h`, and mac80211 callbacks like `ieee80211_scan_completed()`. Outbound management packets are funneled through `rsi_send_internal_mgmt_frame()` into the common TX queues.
- Risks: this file embeds protocol ABI details directly into packed frame construction; any struct/layout mismatch is fatal. Rate-selection logic mixes legacy and HT masks and uses custom sorting/mapping; it is easy to misread and likely sensitive to off-by-one/bitmap conventions. The FSM has many state-conditioned side effects and can fall back to `FSM_CARD_NOT_READY`.
- Study notes: read in order: defaults -> frame builders -> `rsi_handle_card_ready()` -> `rsi_handle_ta_confirm_type()` -> `rsi_mgmt_pkt_recv()`. That sequence explains most device bring-up behavior.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_ps.c`
- Purpose: small power-save state machine around firmware sleep/wake requests.
- Important symbols/config: `str_psstate()`, `rsi_default_ps_params()`, `rsi_enable_ps()`, `rsi_disable_ps()`, `rsi_conf_uapsd()`, `rsi_handle_ps_confirm()`, and the internal state transition helper `rsi_modify_ps_state()`.
- Integration role: called from mac80211 config paths and WoW/coex flows; emits PS requests through `rsi_send_ps_request()` and updates `adapter->ps_state` only when firmware confirms.
- Dependencies: depends on `struct rsi_ps_info` and `enum ps_state` from `rsi_ps.h`, shared adapter state from `rsi_main.h`, and request emission in `rsi_91x_mgmt.c`.
- Risks: state transitions are strict and single-threaded by assumption; unexpected confirm ordering or lost confirms leave PS stuck in transitional states. `rsi_conf_uapsd()` toggles PS off then back on, so failures mid-sequence could desynchronize host vs firmware PS state.
- Study notes: this file is intentionally narrow; pair it with `rsi_send_ps_request()` in `rsi_91x_mgmt.c` and the mac80211 `IEEE80211_CONF_CHANGE_PS` handling.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_sdio.c`
- Purpose: SDIO transport driver: probe/remove, register and block I/O, card reset/reinit, firmware/register access, RX interrupt wiring, and PM hooks.
- Important symbols/config: module param `dev_oper_mode`, low-level CMD52/CMD53 helpers, `rsi_reset_card()`, `rsi_sdio_*register*()`, `rsi_sdio_host_intf_write_pkt()`, `rsi_probe()`, `rsi_disconnect()`, PM handlers (`rsi_suspend`, `rsi_resume`, `rsi_freeze`, `rsi_thaw`, `rsi_restore`), and `sdio_host_intf_ops`.
- Integration role: instantiates the common RSI core via `rsi_91x_init()`, fills `adapter->host_intf_ops`, starts the SDIO RX thread, claims IRQs, and invokes `rsi_hal_device_init()`. Reinit for hibernate/resume is exposed through `host_intf_ops->reinit_device`.
- Dependencies: MMC/SDIO kernel APIs, common driver init/deinit from `rsi_91x_main.c`, RX thread from `rsi_91x_sdio_ops.c`, mac80211 detach helpers, and HAL init/reset helpers.
- Risks: reset/reinit logic directly manipulates MMC host/card state and assumes specific controller behavior, including timeout semantics after reset. The PM path mutates `fsm_state` aggressively; correctness depends on later reinitialization completing cleanly.
- Study notes: focus on `rsi_probe()` for normal bring-up, `rsi_sdio_reinit_device()` for resume, and `rsi_reset_chip()` for hard reset/watchdog programming.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_sdio_ops.c`
- Purpose: SDIO RX-side operational helpers: slave-register setup, interrupt-driven receive loop, packet fetch, and hardware queue/buffer status monitoring.
- Important symbols/config: `rsi_sdio_master_access_msword()`, RX thread entry `rsi_sdio_rx_thread()`, `rsi_process_pkt()`, `rsi_init_sdio_slave_regs()`, `rsi_rx_handler()`, `rsi_sdio_check_buffer_status()`, `rsi_sdio_determine_event_timeout()`.
- Integration role: this is the active SDIO datapath after probe. Interrupt handler in `rsi_91x_sdio.c` only wakes the RX thread; this file reads interrupt status, acknowledges bits, drains pending packets, and kicks the TX scheduler when buffers free up.
- Dependencies: `rsi_read_pkt()` for frame parsing, register I/O from `rsi_91x_sdio.c`, and shared `struct rsi_91x_sdiodev` counters/flags from `rsi_sdio.h`.
- Risks: `rsi_rx_handler()` loops until it reads zero interrupt status, so any stuck interrupt bit can starve work. Buffer-full heuristics use a static `counter`, making behavior cross-call and effectively global within the function.
- Study notes: this file is key for understanding host/firmware backpressure. Follow `PKT_BUFF_AVAILABLE`, `FW_ASSERT_IND`, and `MSDU_PKT_PENDING` handling.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_usb.c`
- Purpose: USB transport driver: endpoint discovery, control/bulk transfers, URB submission, reset, probe/remove, and minimal PM stubs.
- Important symbols/config: module param `dev_oper_mode`, `rsi_usb_card_write()`, register read/write helpers, URB callbacks `rsi_rx_done_handler()` / `rsi_rx_urb_submit()`, `rsi_init_usb_interface()`, `rsi_probe()`, `rsi_disconnect()`, `usb_host_intf_ops`.
- Integration role: analogous to the SDIO file, but using USB control messages for register access and bulk endpoints for packet data. It initializes transport state, then relies on common core init and the RX thread in `rsi_91x_usb_ops.c`.
- Dependencies: USB core APIs, common init/deinit, `rsi_hal_device_init()`, and bus-neutral `rsi_read_pkt()` parsing.
- Risks: RX completion resubmits URBs immediately and queues SKBs into a bounded software queue; overload drops packets. PM is effectively unimplemented (`-ENOSYS`), so runtime suspend/resume support is incomplete in this file.
- Study notes: compare with SDIO transport to separate bus mechanics from shared driver logic. `rsi_probe()` also conditionally skips firmware load if a firmware-status register says it is already running.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_usb_ops.c`
- Purpose: USB RX worker thread.
- Important symbols/config: single entry point `rsi_usb_rx_thread()`.
- Integration role: drains `dev->rx_q`, calls `rsi_read_pkt(common, skb->data, 0)` for each completed URB payload, frees SKBs, and terminates cleanly on `thread_done`.
- Dependencies: USB completion path in `rsi_91x_usb.c` enqueues SKBs and signals `rx_thread.event`; packet parsing is delegated to common code.
- Risks: on a parse error it breaks out of the inner loop and leaves any later queued SKBs for the next wakeup; recovery relies on future events. There is no per-packet isolation beyond logging and queue purge at thread exit.
- Study notes: tiny file, but it confirms that USB and SDIO share the same higher-level frame format and parser.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_boot_params.h`
- Purpose: boot-parameter ABI definitions for firmware initialization, including PLL and clock programming layouts for 9113-style and 9116-style devices.
- Important symbols/config: `VALID_20`, `VALID_40`, `UMAC_CLK_*`, bit definitions for switch/clock configuration, packed structs `bootup_params` and `bootup_params_9116`, and the nested PLL/switch-clock structs.
- Integration role: consumed directly by `rsi_91x_mgmt.c` to populate bootup frames sent during the init FSM.
- Dependencies: Linux endian types and bit macros; no code, but layout correctness is protocol-critical.
- Risks: packed structs and mixed `__le16`/`__le32` fields must match firmware expectations exactly. Any change here is an ABI change, not a local refactor.
- Study notes: use this header when decoding the static boot parameter blobs in `rsi_91x_mgmt.c`.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_coex.h`
- Purpose: coexistence-mode interface definition for optional Wi-Fi/BT shared operation.
- Important symbols/config: `CONFIG_RSI_COEX` gate, `struct rsi_coex_ctrl_block`, queue count `NUM_COEX_TX_QUEUES`, and prototypes `rsi_coex_attach/detach/send_pkt/recv_pkt`.
- Integration role: lets common/main/transport code compile against coex support without embedding implementation details.
- Dependencies: `rsi_common.h` and external coex implementation not shown here.
- Risks: interface is minimal and opaque; most correctness depends on matching semantics in the hidden implementation.
- Study notes: visible call sites are in `rsi_91x_main.c`, `rsi_91x_sdio.c`, and `rsi_91x_usb.c`.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_common.h`
- Purpose: shared inline utilities and public prototypes for the RSI driver core.
- Important symbols/config: event/thread helpers (`rsi_init_event`, `rsi_wait_event`, `rsi_set_event`, `rsi_reset_event`, `rsi_create_kthread`, `rsi_kill_thread`), firmware name `FIRMWARE_RSI9113`, queue fullness constants, and core function declarations.
- Integration role: glue header for transport/core/mac80211 layers. The event/thread helpers are used throughout the TX thread and SDIO/USB RX threads.
- Dependencies: needs `struct rsi_event`, `struct rsi_thread`, `struct rsi_common`, `struct rsi_hw` from included headers during compilation.
- Risks: `rsi_wait_event()` uses interruptible waits and overloads `timeout == 0` to mean forever; callers must follow that convention consistently.
- Study notes: small but central; it captures the driver’s homegrown thread/event model.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_debugfs.h`
- Purpose: debugfs interface declaration with a no-op stub path when `CONFIG_RSI_DEBUGFS` is disabled.
- Important symbols/config: `rsi_init_dbgfs()`, `rsi_remove_dbgfs()`, `struct rsi_dbg_files`, `struct rsi_debugfs`, `MAX_DEBUGFS_ENTRIES`.
- Integration role: lets attach/detach code optionally register per-device debugfs state without scattering `#ifdef`s.
- Dependencies: `rsi_main.h` for core types and Linux `debugfs.h`.
- Risks: none in this header beyond ABI expectations for the hidden implementation.
- Study notes: only the stubs and struct shells are visible here; behavior lives elsewhere.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_hal.h`
- Purpose: hardware/firmware-facing constants, register addresses, bootloader protocol definitions, descriptor layouts, and HAL function prototypes.
- Important symbols/config: device opmodes, watchdog/reset registers, USB/SDIO/GSPI related addresses, bootloader command constants, firmware offsets, packed descriptor structs (`rsi_mgmt_desc`, `rsi_data_desc`, `rsi_bt_desc`), and `rsi_hal_device_init()` / packet-prep/send prototypes.
- Integration role: shared protocol/ABI contract for bring-up, firmware download, descriptor construction, and transport-independent send logic.
- Dependencies: consumed broadly by transport code, management code, and firmware-loader code not shown here.
- Risks: this header mixes many unrelated ABI surfaces; incorrect constants or descriptor layouts would break device communication in hard-to-debug ways.
- Study notes: pair this with `rsi_91x_mgmt.c` and transport files to map frame types and reset sequences.

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_main.h`
- Purpose: primary internal type/state header for the RSI driver.
- Important symbols/config: debug zones, FSM enum `RSI_FSM_STATES`, queue constants, WoWLAN flags, `struct skb_info`, `struct vif_priv`, `struct cqm_info`, `struct rsi_rate_config`, the main state objects `struct rsi_common` and `struct rsi_hw`, and `struct rsi_host_intf_ops`.
- Integration role: defines almost all shared mutable state spanning firmware init, queues, MAC state, scan/ROC, PS, keys, stations, transport hooks, and debugfs.
- Dependencies: mac80211/cfg80211 core structs, `rsi_ps.h`, and bus-specific `rsi_dev` private structs referenced as opaque pointers.
- Risks: `struct rsi_common` is very large and cross-cutting; many files mutate the same flags under different locks, so understanding lock discipline is essential. Host-interface ops are partly optional (`reinit_device`, `ta_reset`), so call sites must respect transport capabilities.
- Study notes: this header is the map of the subsystem. Read it early, then revisit once the init FSM and mac80211 ops make sense.
