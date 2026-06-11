## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_init.c`
Purpose: module/bootstrap layer for the `ath9k_htc` USB/HTC driver. It exposes module parameters, builds the `ath_hw`/`ath9k_htc_priv` state, wires register access through WMI, connects HTC services, and registers the device with mac80211.

- Important symbols/config:
  - Module params: `ath9k_debug`, `htc_modparam_nohwcrypt`, `ath9k_htc_btcoex_enable`, `ath9k_ps_enable`, `htc_use_dev_fw`, optional LED blink config.
  - Power-save adapter ops: `ath9k_htc_ps_ops` bridges generic ATH power calls to HTC-specific wake/restore functions.
  - Register transport hooks: `ath9k_regread`, `ath9k_multi_regread`, `ath9k_regwrite*`, `ath9k_reg_rmw*` populate `ah->reg_ops`, so all `REG_*` macros in `hw.c` route over WMI/firmware instead of MMIO.
  - USB bus hooks: `ath9k_usb_bus_ops` supplies cache-size and EEPROM read behavior for the USB variant.
  - Capability setup: `ath9k_set_hw_capab()` fills mac80211/wiphy feature bits, interface combinations, headroom, antennas, and bands from EEPROM/hardware caps.

- Dependencies/integration:
  - Consumes HTC host services from `htc_hst.c` via `htc_connect_service()`/`htc_init()`.
  - Uses `hw.c`/`hw.h` core initialization via `ath9k_hw_init()`, queue setup, capability probing, and reset/power APIs.
  - Registers `ath9k_htc_ops` from `htc_drv_main.c` into `ieee80211_alloc_hw()`.
  - RX/TX subsystems come from `htc_drv_txrx.c`.

- Notable flow:
  - `ath9k_htc_probe_device()` allocates mac80211 hw, waits for firmware target ready, initializes WMI, binds HTC services, initializes device state, then marks `priv->initialized = true`.
  - `ath9k_init_htc_services()` maps WMI/BEACON/CAB/UAPSD/MGMT/data ACs to HTC endpoints and sets firmware credits differently for AR7010 vs others.
  - `ath9k_init_firmware_version()` enforces minimum FW version and toggles `HTC_FWFLAG_NO_RMW` for older firmware, changing later register-write behavior.

- Risks/study notes:
  - `ath9k_multi_regread()` uses fixed local arrays of 8 entries and does not validate `count`; safe use depends on callers never exceeding 8.
  - Buffered register writes/RMW use atomic nesting counters plus mutex-protected flushes; read this together with `hw.h`’s `REG_*` macros to understand how large init/reset sequences are batched over firmware.
  - Error unwinding is layered and important: partial failures after WMI/HTC setup deallocate URBs/WMI before freeing hw.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_main.c`
Purpose: main mac80211 operations for the HTC driver. It handles start/stop, interface and station lifecycle, channel changes, power-save coordination, ANI scheduling, bitrate/rate-control synchronization, and BSS/beacon state changes.

- Important symbols/config:
  - Power helpers: `ath9k_htc_setpower()`, `ath9k_htc_ps_wakeup()`, `ath9k_htc_ps_restore()`, `ath9k_ps_work()`.
  - Reset/channel logic: `ath9k_htc_reset()` and `ath9k_htc_set_channel()` stop RX/TX paths, reset hardware via `ath9k_hw_reset()`, restart WMI receive, set firmware PHY mode, and reconfigure VIF/beacon state.
  - Interface/station provisioning: `ath9k_htc_add_interface()`, `ath9k_htc_remove_interface()`, `ath9k_htc_add_station()`, `ath9k_htc_remove_station()`, monitor-mode special cases.
  - Rate sync to firmware: `ath9k_htc_setup_rate()`, `ath9k_htc_send_rate_cmd()`, `ath9k_htc_update_rate()`, `ath9k_htc_sta_rc_update_work()`.
  - Exported ops table: `struct ieee80211_ops ath9k_htc_ops`.

- Dependencies/integration:
  - Uses WMI command macros heavily (`WMI_CMD`, `WMI_CMD_BUF`) to mirror mac80211 state into firmware.
  - Relies on `htc_drv_txrx.c` for queue drain and aggregation state interaction.
  - Uses many `hw.c` services: reset, TSF, opmode, slottime/global settings, RX filter, ANI/calibration, power modes.
  - Beacon/rfkill/BT coexistence/debug helpers are referenced but defined elsewhere in the ath9k tree.

- Behavioral role:
  - Serves as the policy layer translating mac80211 abstractions into firmware-visible VIF/node/rate/aggregation objects.
  - Maintains counters/bitmaps such as `vif_slot`, `sta_slot`, `num_*_vif`, `num_sta_assoc_vif`, and uses them to derive opmode, BSSID mask, ANI behavior, and monitor constraints.
  - Handles scanning transitions by setting `ATH_OP_SCANNING`, stopping ANI, and later reconfiguring VIF state.

- Risks/study notes:
  - Monitor mode is firmware-constrained to a single special interface, so null-`vif` transmit paths depend on `priv->ah->is_monitoring`.
  - Many operations assume strict pairing of `ps_wakeup()`/`ps_restore()` around firmware/hardware access; mispairing would corrupt `ps_usecount`.
  - Aggregation state is split between firmware commands and host-side `tid_state[]`; inspect together with TX completion logic in `htc_drv_txrx.c`.
  - Interface removal updates BSSID mask after deleting the VIF; this is correct but worth tracing because the mask is derived from remaining active interfaces.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_drv_txrx.c`
Purpose: HTC-side TX/RX datapath. It maps mac80211 frames onto firmware headers/endpoints, tracks outstanding TX slots/status, throttles queues, converts firmware RX status to mac80211 RX status, and owns RX tasklet/buffer recycling.

- Important symbols/config:
  - Queue/slot management: `ath9k_htc_check_stop_queues()`, `ath9k_htc_check_wake_queues()`, `ath9k_htc_tx_get_slot()`, `ath9k_htc_tx_clear_slot()`.
  - TX encapsulation: `ath9k_htc_tx_mgmt()`, `ath9k_htc_tx_data()`, `ath9k_htc_tx_start()`.
  - TX completion path: `ath9k_htc_txep()`, `ath9k_htc_txstatus()`, `ath9k_htc_tx_process()`, `ath9k_htc_tx_cleanup_timer()`, `ath9k_htc_tx_drain()`.
  - RX path: `ath9k_htc_rxep()`, `ath9k_rx_tasklet()`, `ath9k_rx_prepare()`, `ath9k_host_rx_init()`, `ath9k_htc_calcrxfilter()`.

- Dependencies/integration:
  - Endpoint IDs come from HTC service connection in `htc_drv_init.c`.
  - Uses rate/filter/crypto helpers from the common ath9k stack (`ath9k_cmn_*`, `ath9k_htc_err_stat_rx`, `ath_cmn_process_fft`).
  - Hands packets/status to mac80211 via `ieee80211_rx()` and `ieee80211_tx_status_skb()`.

- Integration role:
  - TX frames get a driver-private HTC header with `cookie` slot IDs; later TX status events match by `(epid,cookie)` rather than direct pointer identity.
  - RX frames arrive as firmware status header + payload; the driver validates lengths/key indexes, strips the HTC RX header, and translates PHY/MCS/band/RSSI metadata.
  - Cleanup timer is a recovery path for out-of-order or missing TX status events, using `pending_tx_events` plus timestamp-based queue scavenging.

- Risks/study notes:
  - TX queue ordering is partly per-endpoint SKB queue plus asynchronous WMI status matching; read cleanup logic carefully to understand timeout behavior.
  - `ath9k_rx_prepare()` treats malformed length/status conservatively and drops before mac80211; this is the main boundary validation for firmware RX data.
  - `ath9k_tx_cleanup()` is empty; actual teardown is centralized in `ath9k_htc_tx_drain()`.
  - `get_hw_qnum()` remaps mac80211 queue numbering to hardware AC queues in a non-obvious order; `conf_tx` in `htc_drv_main.c` depends on this mapping.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_hst.c`
Purpose: host-side HTC transport/session manager between the ath9k HTC driver and the lower HIF USB transport. It frames outbound HTC messages, assigns services to endpoints/pipes, handles target-ready/connect/setup control messages, and dispatches RX/TX completions to endpoint callbacks.

- Important symbols/config:
  - Packet send core: `htc_issue_send()`, `htc_send()`, `htc_send_epid()`.
  - Control sequencing: `htc_connect_service()`, `htc_config_pipe_credits()`, `htc_setup_complete()`, `htc_init()`.
  - RX/TX callbacks from HIF: `ath9k_htc_rx_msg()`, `ath9k_htc_txcompletion_cb()`.
  - Device lifecycle wrappers: `ath9k_htc_hw_alloc()`, `ath9k_htc_hw_init()`, `ath9k_htc_hw_deinit()`.

- Dependencies/integration:
  - Depends on `struct ath9k_htc_hif` from `htc_hst.h` for transport-specific `send/start/stop/sta_drain`.
  - Exposes endpoint callback dispatch used by the driver’s RX/TX code (`ath9k_htc_rxep`, `ath9k_htc_txep`, WMI callbacks).
  - `ath9k_htc_hw_init()` bridges transport bring-up into `ath9k_htc_probe_device()` from `htc_drv_init.c`.

- Behavioral role:
  - Endpoint 0 is reserved for HTC control. Other endpoints are optimistically pre-filled with requested service metadata, then rebound to the endpoint ID returned by firmware.
  - `service_to_ulpipe()`/`service_to_dlpipe()` hard-code service-to-USB-pipe routing.
  - RX control path recognizes firmware panic signatures and special endpoint-0 HTC messages before handing data endpoints upward.

- Risks/study notes:
  - `htc_process_conn_rsp()` only completes `cmd_wait` on success; failure sets `conn_rsp_epid = ENDPOINT_UNUSED` but does not signal completion, so callers rely on timeout for failed service responses.
  - `ENDPOINT_MAX` is 22 while enum names stop at `ENDPOINT8`; array size exceeds explicitly named IDs and must match firmware endpoint numbering assumptions elsewhere.
  - Trailer handling in `ath9k_htc_rx_msg()` trims using `htc_hdr->control[0]`; this is firmware ABI-sensitive and should be studied with HTC message format definitions.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/htc_hst.h`
Purpose: ABI/header for the host HTC layer. It defines transport hooks, endpoint/message structures, service IDs, completion flags, and public HTC APIs used by the ath9k HTC driver.

- Important symbols/config:
  - Transport vtable: `struct ath9k_htc_hif` with `start`, `stop`, `sta_drain`, `send`, and control pipe IDs.
  - On-wire HTC headers/messages: `htc_frame_hdr`, `htc_ready_msg`, `htc_config_pipe_msg`, `htc_conn_svc_msg`, `htc_conn_svc_rspmsg`, `htc_comp_msg`, panic payloads.
  - Endpoint/callback state: `struct htc_endpoint`, `struct htc_ep_callbacks`, `struct htc_target`.
  - Service IDs: `WMI_CONTROL_SVC`, `WMI_BEACON_SVC`, `WMI_CAB_SVC`, `WMI_UAPSD_SVC`, `WMI_MGMT_SVC`, `WMI_DATA_*_SVC`.
  - Control flags: `HTC_OP_START_WAIT`, `HTC_OP_CONFIG_PIPE_CREDITS`, `HTC_FLAGS_RECV_TRAILER`.

- Dependencies/integration:
  - Included by both `htc_hst.c` and the higher driver files through `htc.h`.
  - Encodes the firmware-facing control ABI, especially big-endian fields via `__be16`/`__be32` and `__packed`.

- Risks/study notes:
  - `enum htc_endpoint_id` declares a sparse conceptual range ending at `ENDPOINT_MAX = 22`; code must treat it as count/limit, not a concrete usable endpoint.
  - Because these structs are packed wire formats, any field/order change is ABI-breaking.
  - Service ID composition via `MAKE_SERVICE_ID(group,index)` is simple but central; trace these constants when reading service connection code.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hw-ops.h`
Purpose: thin inline wrapper layer over `ath_hw.ops` and `ath_hw.private_ops`. It gives the rest of the driver family a stable call surface while hiding hardware-family-specific callback tables.

- Important symbols/config:
  - Public-ish wrappers: `ath9k_hw_rxena()`, `ath9k_hw_calibrate()`, `ath9k_hw_getisr()`, `ath9k_hw_set_txdesc()`, `ath9k_hw_txprocdesc()`, `ath9k_hw_get_duration()`.
  - Private-op wrappers for PHY/reset/calibration internals: `ath9k_hw_rf_set_freq()`, `ath9k_hw_process_ini()`, `ath9k_hw_init_bb()`, `ath9k_hw_set_delta_slope()`, `ath9k_hw_init_cal()`, `ath9k_hw_fast_chan_change()`, `ath9k_hw_set_radar_params()`, `ath9k_hw_ani_cache_ini_regs()`.
  - Optional feature wrappers are guarded, especially BT coexistence/AIC helpers.

- Dependencies/integration:
  - All wrappers depend on callback tables populated during attach in `hw.c` (`ar9002_hw_attach_ops()`, `ar9003_hw_attach_ops()`).
  - Used heavily by `hw.c` to keep reset/channel/ANI code generic across chip families.

- Risks/study notes:
  - Some wrappers null-check optional callbacks; others assume presence. When tracing a crash path, distinguish mandatory vs optional hooks.
  - This header is central for understanding how `ath9k_hw_reset()` in `hw.c` delegates per-family behavior without visible direct calls.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hw.c`
Purpose: core ath9k hardware engine. It handles chip identification, reset/power sequencing, EEPROM/capability discovery, PLL/channel programming, queue/DMA/interrupt initialization, TSF/timer management, GPIO, beacon timing, and general register-level hardware control.

- Important symbols/config:
  - Initialization/reset path: `ath9k_hw_init()`, `__ath9k_hw_init()`, `ath9k_hw_reset()`, `ath9k_hw_chip_reset()`, `ath9k_hw_set_reset_reg()`, `ath9k_hw_setpower()`.
  - Capability/config discovery: `ath9k_hw_read_revisions()`, `ath9k_hw_post_init()`, `ath9k_hw_fill_cap_info()`, `ath9k_hw_init_defaults()`, `ath9k_hw_init_config()`.
  - Channel/PHY plumbing: `ath9k_hw_channel_change()`, `ath9k_hw_init_pll()`, `ath9k_hw_set_clockrate()`, `ath9k_hw_apply_txpower()`, `ath9k_hw_init_global_settings()`.
  - RX/TX/beacon control: `ath9k_hw_setrxfilter()`, `ath9k_hw_beaconinit()`, `ath9k_hw_set_sta_beacon_timers()`, `ath9k_hw_setopmode()`, `ath9k_hw_set_dma()`.
  - TSF/generic timers/GPIO: `ath9k_hw_gettsf64()`, `ath9k_hw_settsf64()`, `ath9k_hw_reset_tsf()`, generic timer alloc/start/stop, GPIO request/get/set helpers.

- Dependencies/integration:
  - Uses the abstract register/bus ops from `hw.h`; on USB/HTC those are backed by WMI register RPCs from `htc_drv_init.c`.
  - Relies on family-specific callbacks attached through `hw-ops.h` wrappers and attach helpers.
  - Feeds capability and timing data upward to the HTC/mac80211 layers.

- Integration role:
  - This is the common hardware substrate shared across PCI and USB/HTC forms; USB-specific behavior mainly appears through bus type checks and alternate register access.
  - Reset logic preserves/restores TSF, applies chip-family workarounds, loads INI tables, recalibrates, restores chainmask/GPIO/LED state, and programs radar/MCI/BT coexistence features when available.
  - Capability fill populates `ath_hw.caps`, chainmasks, RFKill/GPIO properties, autosleep, EDMA/LDPC/DFS/PAPRD/MCI support, etc.

- Risks/study notes:
  - Large amounts of behavior are chip-revision gated; when tracing a bug, always identify `macVersion`, `macRev`, `devid`, and USB vs PCI path first.
  - Register buffering macros (`ENABLE_REGWRITE_BUFFER`, `REGWRITE_BUFFER_FLUSH`, RMW equivalents) materially change execution on HTC because writes become batched WMI commands.
  - Fast channel change (`ath9k_hw_do_fastcc`) has many preconditions and silent fallback to full reset; worth studying if channel switch performance matters.
  - Power/reset code touches many ordering-sensitive registers and delays; changes here are high risk for device bring-up and suspend/resume.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/hw.h`
Purpose: primary hardware-facing interface/definition header for ath9k. It defines device IDs, register access macros, capability flags, key structs (`ath_hw`, `ath9k_channel`, `ath9k_hw_capabilities`, `ath9k_ops_config`), callback tables, and exported hardware API prototypes.

- Important symbols/config:
  - Register abstraction macros: `REG_READ`, `REG_WRITE`, `REG_RMW`, `ENABLE_REGWRITE_BUFFER`, `REGWRITE_BUFFER_FLUSH`, `ENABLE_REG_RMW_BUFFER`, `REG_RMW_BUFFER_FLUSH`.
  - Capability bits: `enum ath9k_hw_caps`.
  - Power and channel enums/macros: `enum ath9k_power_mode`, channel flag bits and `IS_CHAN_*` helpers.
  - Core objects: `struct ath_hw`, `struct ath_bus_ops`, `struct ath9k_hw_version`, `struct ath9k_hw_cal_data`, `struct ath9k_ops_config`, `struct ath_hw_ops`, `struct ath_hw_private_ops`.
  - Device IDs and chipset constants define the revision taxonomy used throughout `hw.c`.

- Dependencies/integration:
  - Includes subordinate headers for MAC/PHY/reg/ANI/calibration/EEPROM/BT coexistence and regulatory support.
  - The `ath_hw` struct is the shared state nucleus used by both common hardware code and the HTC driver wrapper.

- Integration role:
  - Encodes the boundary between bus-specific register access and generic hardware logic.
  - Makes the same `ath_hw` core usable for both direct-register buses and the HTC-over-WMI USB transport by swapping in different `reg_ops`/`bus_ops`.

- Risks/study notes:
  - `struct ath_hw` is large and highly stateful; many fields are mutated across reset/power/channel paths, so lifecycle assumptions matter.
  - The register macros are not mere convenience: on HTC they invoke firmware-mediated RPCs, which changes latency and batching semantics substantially.
  - `enum ath9k_hw_caps` has compile-time feature masking for some bits (`MCI`, `RTT`, BT ant-div), so visible capability values depend on kernel config as well as hardware.
