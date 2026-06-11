## `sources/bpf-next/drivers/staging/most/net/net.c`
- Purpose: MOST core networking component that exposes one `struct net_device` per MOST interface, translating Ethernet frames to/from MOST MEP or MAMAC packet formats and wiring them into `most_component` callbacks.
- Key symbols: `skb_to_mamac()`, `skb_to_mep()`, `pms_is_mamac()`, `most_nd_open()/stop()/start_xmit()`, `comp_probe_channel()/comp_disconnect_channel()/comp_rx_data()`, `on_netinfo()`. `struct net_dev_context` tracks iface, netdev, RX/TX channels, and whether the link uses MAMAC framing.
- Dependencies/integration: uses Linux net core (`net_device`, `sk_buff`, `eth_type_trans`, carrier/dormant state) plus MOST core APIs (`most_start_channel`, `most_get_mbo`, `most_submit_mbo`, configfs/component registration). Registration is split across channel probes: one probe allocates the netdev, the second triggers `register_netdev()`.
- Risks: concurrency is subtle (`probe_disc_mt` plus `list_lock` plus `dev_hold/dev_put`); channel lifecycle assumes both directions exist before netdev use; `comp_rx_data()` reconstructs Ethernet headers differently for MAMAC vs MEP and drops unexpected framing with `-EIO`; comment notes disconnect ordering depends on `ndo_stop()` doing the actual channel shutdown.
- Study notes: MTU is auto-switched in `most_nd_set_mac_address()` based on a “zero-prefix MAC means MAMAC” heuristic; `on_netinfo()` may populate a previously invalid MAC from hardware and toggle carrier/dormant state.

## `sources/bpf-next/drivers/staging/most/video/Kconfig`
- Purpose: Kconfig entry for the MOST V4L2 component.
- Key config: `CONFIG_MOST_VIDEO` is `tristate`, depends on `VIDEO_DEV`, and builds module `most_video`.
- Integration: gates compilation of `video.o` and the V4L2-facing MOST component.
- Study notes: the help text makes clear this is a transport bridge via Video4Linux rather than a hardware capture driver.

## `sources/bpf-next/drivers/staging/most/video/Makefile`
- Purpose: build recipe for the MOST video component.
- Key config: `obj-$(CONFIG_MOST_VIDEO) += most_video.o`; composite object is built from `video.o`.
- Integration: directly ties `CONFIG_MOST_VIDEO` to module output name `most_video`.
- Study notes: single-source module, so almost all behavior lives in `video.c`.

## `sources/bpf-next/drivers/staging/most/video/video.c`
- Purpose: exposes a MOST RX channel as a V4L2 read/poll capture device carrying MPEG payloads.
- Key symbols: `struct most_video_dev`, `struct comp_fh`, `comp_vdev_open()/close()/read()/poll()`, V4L2 ioctl handlers, `comp_probe_channel()/disconnect_channel()/rx_completion()`. Format is hard-coded by `comp_set_format_struct()` to `V4L2_PIX_FMT_MPEG` with tiny placeholder geometry.
- Dependencies/integration: uses V4L2 core (`video_device`, `v4l2_device`, `v4l2_fh`) and MOST core MBO delivery. `comp_probe_channel()` only accepts RX channels of type `MOST_CH_SYNC` or `MOST_CH_ISOC`.
- Risks: single-open policy is implemented via `atomic_t access_ref` initialized to `-1` and checked with `atomic_inc_and_test()`, which is unusual and worth re-validating; `mute` is a workaround for a core-level lifetime bug acknowledged in comments; teardown simulates missing core disconnect callbacks in module exit.
- Study notes: data path is queue-based (`pending_mbos` protected by `list_lock`), read consumes MBOs incrementally via per-file `fh->offs`, and no streaming/buffer queue API is implemented, only read/poll.

## `sources/bpf-next/drivers/staging/nvec/Kconfig`
- Purpose: Kconfig surface for the NVIDIA embedded controller stack and its child function drivers.
- Key config: `MFD_NVEC` selects `MFD_CORE`; child drivers are `KEYBOARD_NVEC`, `SERIO_NVEC_PS2`, `NVEC_POWER`, `NVEC_PAZ00` with standard subsystem dependencies (`INPUT`, `SERIO`, `POWER_SUPPLY`, `LEDS_CLASS`).
- Integration: models NVEC as an MFD parent with keyboard, PS/2 mouse, power, and OEM LED children.
- Study notes: all child modules depend on `MFD_NVEC`; the parent is Tegra-specific (`ARCH_TEGRA`).

## `sources/bpf-next/drivers/staging/nvec/Makefile`
- Purpose: build rules for NVEC parent and child modules.
- Key config: maps each Kconfig symbol to a single object file (`nvec.o`, `nvec_kbd.o`, `nvec_ps2.o`, `nvec_power.o`, `nvec_paz00.o`).
- Integration: the parent and children are separate modules/drivers, despite sharing headers and runtime linkage through MFD.
- Study notes: no library-style shared object; cross-driver ABI is just `nvec.h` and platform/MFD registration names.

## `sources/bpf-next/drivers/staging/nvec/nvec-keytable.h`
- Purpose: static keyboard scan-code translation tables for NVEC keyboard events.
- Key symbols: `code_tab_102us`, `extcode_tab_us102`, `code_tabs[]`.
- Dependencies/integration: consumed by `nvec_kbd.c` to map event payload bytes into Linux input `KEY_*` codes for normal and extended event sizes.
- Risks: many entries are `0`, so unmapped firmware scan codes are silently ignored; layout is US 102-key specific and hard-coded.
- Study notes: the table choice is indexed by event “size” (`NVEC_2BYTES`, `NVEC_3BYTES`) rather than an explicit extended-prefix parser.

## `sources/bpf-next/drivers/staging/nvec/nvec.c`
- Purpose: NVEC core driver implementing Tegra I2C-slave-side transport, message pooling, sync/async command APIs, notifier fanout, suspend/power-off hooks, and MFD child registration.
- Key symbols: `nvec_msg_alloc()/free()`, `nvec_write_async()/sync()`, `nvec_request_master()`, `nvec_dispatch()`, `nvec_interrupt()`, `tegra_init_i2c_slave()`, `tegra_nvec_probe()`. `nvec_devices[]` defines child platform devices.
- Dependencies/integration: depends on Tegra clock/reset/MMIO/GPIO/IRQ APIs, MFD core, and notifier chains. Child drivers consume exported notifier and write APIs from `nvec.h`.
- Risks: transport is an interrupt-driven state machine over slave I2C register bits; sync completion matches only the first two request bytes (`sync_write_pending`), so protocol uniqueness matters; comments document core quirks/workarounds (battery incomplete RX, global event toggling, `pm_power_off` ownership FIXME).
- Study notes: outgoing TX reserves only upper 75% of the message pool to keep RX capacity available; unhandled control events fall through to `nvec_status_notifier()` for diagnostics; probe enables global EC events, unmutes speakers, and enables lid/power-button event masks.

## `sources/bpf-next/drivers/staging/nvec/nvec.h`
- Purpose: shared NVEC transport ABI between the core driver and its child drivers.
- Key symbols: `NVEC_POOL_SIZE`, `NVEC_MSG_SIZE`, `enum nvec_event_size`, `enum nvec_msg_type`, `struct nvec_msg`, `struct nvec_chip`, and exported prototypes (`nvec_write_async`, `nvec_write_sync`, notifier registration, `nvec_msg_free`).
- Dependencies/integration: core owns `struct nvec_chip`; child platform drivers retrieve it from `pdev->dev.parent` and use these APIs for command/notification exchange.
- Risks: the header documents that TX and RX message formats differ and are “not documented yet”; consumers need to parse raw payloads carefully.
- Study notes: `struct nvec_chip` contains both transport state machine fields and synchronization primitives, so this header is effectively the internal driver ABI.

## `sources/bpf-next/drivers/staging/nvec/nvec_kbd.c`
- Purpose: NVEC keyboard child driver, mapping EC keyboard events to Linux input and programming keyboard wake/LED state.
- Key symbols: `nvec_keys_notifier()`, `nvec_kbd_event()`, `nvec_kbd_toggle_led()`, `nvec_kbd_probe()/remove()`, global `keys_dev`.
- Dependencies/integration: registers a single `input_dev`, subscribes to NVEC notifier events, and sends keyboard commands via `nvec_write_sync/async`.
- Risks: uses one global device state (`keys_dev`), so the design assumes only one NVEC keyboard instance; Caps Lock LED handling explicitly works around a firmware bug by setting bits `0|1|2`.
- Study notes: probe pushes several initialization commands in sequence: enable keyboard, configure wake, enable wake key reporting, clear LEDs.

## `sources/bpf-next/drivers/staging/nvec/nvec_paz00.c`
- Purpose: small OEM-specific NVEC child exposing PAZ00 side LEDs through the LED class.
- Key symbols: `NVEC_LED_REQ`, `struct nvec_led`, `nvec_led_brightness_set()`, `nvec_paz00_probe()`.
- Dependencies/integration: uses LED subsystem `led_classdev` plus `nvec_write_async()` to send an OEM command (`0x0d 0x10 0x45 0x10 <value>`).
- Risks: no explicit remove callback; relies on devm-managed lifetime. Brightness values are passed directly into firmware with `NVEC_LED_MAX` 8, so hardware expectations are implicit.
- Study notes: state is simple enough that userspace-visible brightness is manually mirrored in `cdev.brightness`.

## `sources/bpf-next/drivers/staging/nvec/nvec_power.c`
- Purpose: NVEC power-supply child driver exposing AC status and battery data through the power_supply subsystem, with polling plus notifier-driven updates.
- Key symbols: `struct nvec_power`, `struct bat_response`, `nvec_power_notifier()`, `nvec_power_bat_notifier()`, `nvec_power_poll()`, probe/remove paths, `nvec_psy_desc` and `nvec_bat_psy_desc`.
- Dependencies/integration: two MFD child instances are distinguished by `pdev->id` (`AC` and `BAT`); they share global `nvec_psy`/`nvec_bat_psy` handles and receive EC updates through the notifier chain.
- Risks: AC/battery `power_supply *` pointers and polling `counter` are global, so multi-instance scalability is poor; string responses copy `res->length - 2` bytes into fixed 30-byte buffers without visible bounds checks here; polling comments note that querying too much at once overloads the EC.
- Study notes: manufacturing/static battery data is primed by `get_bat_mfg_data()`, while runtime values are round-robined every 5 seconds.

## `sources/bpf-next/drivers/staging/nvec/nvec_ps2.c`
- Purpose: NVEC PS/2 mouse child driver that bridges EC mouse traffic into the serio subsystem.
- Key symbols: `ps2_startstreaming()`, `ps2_stopstreaming()`, `ps2_sendcommand()`, `nvec_ps2_notifier()`, `nvec_mouse_probe()/remove()`, global `ps2_dev`.
- Dependencies/integration: registers a `serio` port, sends/receives NVEC PS/2 commands through the core transport, and feeds bytes to `serio_interrupt()`.
- Risks: again uses a singleton global state; RX parser assumes fixed message layouts for `NVEC_PS2_EVT` and `NVEC_PS2`; PM suspend/resume simply reissues disable/enable and streaming commands with no deeper recovery.
- Study notes: `AUTO_RECEIVE_N` is set to a fixed `PACKET_SIZE` of 6 bytes, matching typical PS/2 packet streaming expectations.

## `sources/bpf-next/drivers/staging/octeon/Kconfig`
- Purpose: Kconfig entry for the Cavium Octeon built-in ethernet driver.
- Key config: `CONFIG_OCTEON_ETHERNET` depends on `CAVIUM_OCTEON_SOC || COMPILE_TEST`, `NETDEVICES`, and selects `PHYLIB` and `MDIO_OCTEON`.
- Integration: gates the multi-file Octeon ethernet stack and its MDIO dependency.
- Study notes: help text scopes support to CN3XXX/CN5XXX families.

## `sources/bpf-next/drivers/staging/octeon/Makefile`
- Purpose: build recipe for the Octeon ethernet driver.
- Key config: composite `octeon-ethernet.o` is assembled from protocol/link/memory/RX/TX/MDIO helpers plus the top-level `ethernet.o`.
- Integration: reflects a split between common device lifecycle, RX/TX datapath, interface-mode helpers, and MDIO/PHY support.
- Study notes: there is no separate library; cross-file interfaces are internal headers in this directory.

## `sources/bpf-next/drivers/staging/octeon/ethernet-defines.h`
- Purpose: compile-time driver tunables and shared constants for Octeon ethernet.
- Key symbols: `REUSE_SKBUFFS_WITHOUT_FREE`, `USE_ASYNC_IOBDMA`, `MAX_OUT_QUEUE_DEPTH`, FAU register offsets, `TOTAL_NUMBER_OF_PORTS`.
- Dependencies/integration: included by RX/TX/memory/interface helpers to decide datapath behavior and FAU accounting.
- Risks: `REUSE_SKBUFFS_WITHOUT_FREE` explicitly trades safety for performance; comments warn about bizarre networking bugs if reused buffers keep stale stack state.
- Study notes: `USE_ASYNC_IOBDMA` is compile-time derived from CVMSEG size, not runtime detected.

## `sources/bpf-next/drivers/staging/octeon/ethernet-mdio.c`
- Purpose: ethtool/PHY glue for Octeon netdevs.
- Key symbols: `cvm_oct_ethtool_ops`, `cvm_oct_ioctl()`, `cvm_oct_adjust_link()`, `cvm_oct_common_stop()`, `cvm_oct_phy_setup_device()`, `cvm_oct_note_carrier()`.
- Dependencies/integration: uses phylib and OF PHY bindings; common open paths in `ethernet.c` call `cvm_oct_phy_setup_device()`, and link-change callbacks update Octeon helper link state and carrier.
- Risks: if `of_phy_connect()` returns `NULL`, code maps it to `-EPROBE_DEFER`, so a permanently missing PHY node may look like deferred probe; no-PHY mode assumes direct MAC link-up.
- Study notes: `cvm_oct_common_stop()` also disables the GMX port before disconnecting PHY and clearing cached link state.

## `sources/bpf-next/drivers/staging/octeon/ethernet-mdio.h`
- Purpose: header exposing MDIO/PHY-facing operations.
- Key symbols: `cvm_oct_ethtool_ops`, `cvm_oct_ioctl()`, `cvm_oct_phy_setup_device()`.
- Dependencies/integration: pulled into `ethernet.c`, `ethernet-rgmii.c`, and `ethernet-sgmii.c`.
- Study notes: includes a wide set of networking headers, but the actual exported surface is small.

## `sources/bpf-next/drivers/staging/octeon/ethernet-mem.c`
- Purpose: manages FPA pool population and draining for packet buffers and generic memory blocks.
- Key symbols: `cvm_oct_fill_hw_skbuff()`, `cvm_oct_free_hw_skbuff()`, `cvm_oct_fill_hw_memory()`, `cvm_oct_free_hw_memory()`, exported `cvm_oct_mem_fill_fpa()/empty_fpa()`.
- Dependencies/integration: used by driver init/remove and RX pool refill logic; packet pool uses embedded `struct sk_buff *` back-pointers stored before aligned data.
- Risks: alignment/back-pointer scheme is architecture-specific and easy to break if pool size/layout assumptions change; free paths warn when actual pool contents diverge from expected element counts.
- Study notes: non-packet pools use `kmalloc(size + 256)` and stash original allocation just before the aligned FPA pointer.

## `sources/bpf-next/drivers/staging/octeon/ethernet-mem.h`
- Purpose: prototypes for FPA fill/empty helpers.
- Key symbols: `cvm_oct_mem_fill_fpa()`, `cvm_oct_mem_empty_fpa()`.
- Integration: simple internal header shared by core/RX.
- Study notes: no types beyond plain integers, so callers must already know pool IDs and sizes.

## `sources/bpf-next/drivers/staging/octeon/ethernet-rgmii.c`
- Purpose: RGMII/GMII-specific open path and preamble-error workaround logic.
- Key symbols: `cvm_oct_set_hw_preamble()`, `cvm_oct_check_preamble_errors()`, `cvm_oct_rgmii_poll()`, `cvm_oct_rgmii_open()`, `global_register_lock`.
- Dependencies/integration: called from the RGMII netdev ops in `ethernet.c`; interacts with GMX/IPD CSRs and common link-poll/open helpers.
- Risks: 10 Mbps preamble handling is hardware-quirk driven and mutates global/shared registers under a global lock; wrong assumptions here could affect multiple ports.
- Study notes: in PHY mode it still keeps a polling hook solely for preamble diagnostics, even though link state mostly comes from phylib.

## `sources/bpf-next/drivers/staging/octeon/ethernet-rx.c`
- Purpose: RX datapath: POW interrupt/NAPI setup, work dequeue, zero-copy vs copy receive, receive-error handling, and pool refill triggering.
- Key symbols: `oct_rx_group[]`, `cvm_oct_do_interrupt()`, `cvm_oct_check_rcv_error()`, `copy_segments_to_skb()`, `cvm_oct_poll()`, `cvm_oct_napi_poll()`, `cvm_oct_rx_initialize()/shutdown()`.
- Dependencies/integration: uses Octeon POW/SSO/IPD/FPA hardware interfaces plus Linux NAPI and `netif_receive_skb()`. Relies on global `cvm_oct_device[]` mapping ports to netdevs.
- Risks: heavy hardware-specific logic for error codes, segmented buffers, async IOBDMA scratch usage, and group-mask manipulation; zero-copy path assumes FPA-backed single-buffer packets and reuses skb backing memory very carefully.
- Study notes: special preamble-fixup path mirrors the RGMII workaround by software-stripping or nibble-shifting malformed 10 Mbps preambles before accepting packets.

## `sources/bpf-next/drivers/staging/octeon/ethernet-rx.h`
- Purpose: RX helper declarations plus inline packet-pool refill logic.
- Key symbols: `cvm_oct_poll_controller()`, `cvm_oct_rx_initialize()`, `cvm_oct_rx_shutdown()`, `cvm_oct_rx_refill_pool()`.
- Dependencies/integration: refill uses FAU counters and `cvm_oct_mem_fill_fpa()` to replenish the packet pool when TX/RX free accounting says buffers were consumed.
- Risks: refill threshold logic depends on FAU accounting correctness elsewhere; a drift there would starve or overfill pools.
- Study notes: inline form keeps refill cheap from NAPI and delayed-worker call sites.

## `sources/bpf-next/drivers/staging/octeon/ethernet-sgmii.c`
- Purpose: minimal SGMII-specific wrappers.
- Key symbols: `cvm_oct_sgmii_open()`, `cvm_oct_sgmii_init()`.
- Dependencies/integration: delegates almost everything to `cvm_oct_common_open()` and `cvm_oct_common_init()`, using `cvm_oct_link_poll` for non-PHY link polling.
- Risks: explicit `FIXME: Need autoneg logic` shows SGMII support is incomplete.
- Study notes: this file mostly exists to keep interface-mode dispatch clean in `ethernet.c`.

## `sources/bpf-next/drivers/staging/octeon/ethernet-spi.c`
- Purpose: SPI4 interface-specific init, error interrupt handling, retrain logic, and slow SPI4000 speed polling.
- Key symbols: `need_retrain[]`, `cvm_oct_spi_spx_int()`, `cvm_oct_spi_rml_interrupt()`, `cvm_oct_spi_enable_error_reporting()`, `cvm_oct_spi_poll()`, `cvm_oct_spi_init()/uninit()`.
- Dependencies/integration: hooked from SPI-mode netdev ops; uses RML shared interrupt plus SPI/STX/SPX CSR blocks and common init/uninit helpers.
- Risks: global `number_spi_ports` and `need_retrain` arrays make interface-wide state shared; polling intentionally serializes SPI4000 checks to avoid TWSI slowness, so status propagation can lag by seconds.
- Study notes: first SPI port on each interface installs the periodic poll hook and error masks.

## `sources/bpf-next/drivers/staging/octeon/ethernet-tx.c`
- Purpose: TX datapath: packet formatting for PKO or POW, queue/backlog accounting via FAU, cleanup tasklet/watchdog, and optional FPA-backed skb reuse.
- Key symbols: `cvm_oct_xmit()`, `cvm_oct_xmit_pow()`, `cvm_oct_free_tx_skbs()`, `cvm_oct_tx_shutdown_dev()`, cleanup tasklet/watchdog, `CVM_OCT_SKB_CB`, `GET_SKBUFF_QOS`.
- Dependencies/integration: tightly coupled to Octeon PKO/POW/FPA/FAU hardware; used by most netdev ops in `ethernet.c`.
- Risks: this is the highest-risk code path in the subset: asynchronous scratch-register use, multi-queue free-list accounting, hardware gather descriptors, reuse-without-free optimization, and special padding/checksum cases all interact. A bug here can leak buffers, double-free, or corrupt packet metadata.
- Study notes: `QUEUE_CORE` vs `QUEUE_HW` distinguishes whether Linux frees the skb later or hardware may recycle the backing buffer directly; POW transmit builds a synthetic `cvmx_wqe` and copies payload into a packet pool buffer.

## `sources/bpf-next/drivers/staging/octeon/ethernet-tx.h`
- Purpose: TX-side internal API declarations.
- Key symbols: `cvm_oct_xmit()`, `cvm_oct_xmit_pow()`, `cvm_oct_tx_initialize()/shutdown()`, `cvm_oct_tx_shutdown_dev()`, plus `cvm_oct_transmit_qos()` declaration.
- Integration: shared by `ethernet.c` and potentially other internal modules.
- Study notes: `cvm_oct_transmit_qos()` is declared here but not visible in the provided subset.

## `sources/bpf-next/drivers/staging/octeon/ethernet-util.h`
- Purpose: tiny utility header for translating hardware buffer pointers and mapping IPD ports to interface/index numbers.
- Key symbols: `cvm_oct_get_buffer_ptr()`, `INTERFACE()`, `INDEX()`.
- Dependencies/integration: used throughout RX/TX/common code to bridge Octeon hardware addressing conventions into driver logic.
- Risks: `INTERFACE()` panics on illegal port mappings, so callers assume hardware topology is valid.
- Study notes: virtual POW device is special-cased as interface `10`.

## `sources/bpf-next/drivers/staging/octeon/ethernet.c`
- Purpose: top-level Octeon ethernet driver: module parameters, hardware/global init, per-port netdev creation and mode dispatch, common netdev ops, periodic workers, DT port discovery, and teardown.
- Key symbols: module params (`num_packet_buffers`, `pow_receive_group`, `receive_group_order`, `pow_send_group`, `always_use_pow`, `pow_send_list`, `rx_napi_weight`), global `cvm_oct_device[]`, common helpers (`cvm_oct_common_init/open/stop/...`), `cvm_oct_probe()/remove()`.
- Dependencies/integration: binds to DT compatible `"cavium,octeon-3860-pip"`, initializes FPA/IPD/PKO, configures POW receive groups, creates an optional virtual `pow%d` netdev, and allocates one netdev per hardware port with mode-specific ops.
- Risks: lifecycle spans multiple hardware blocks and delayed works; teardown does not visibly unregister fixed-link registrations created in probe; many mode branches depend on helper APIs returning consistent interface/port topology. Several features are controlled by module params that materially change datapath behavior.
- Study notes: periodic per-port work both polls link-specific hooks and refreshes `ndo_get_stats`; RGMII delay settings are DT-driven and also feed `phy_mode` selection (`RGMII`, `RGMII_ID`, etc.).

## `sources/bpf-next/drivers/staging/octeon/octeon-ethernet.h`
- Purpose: main internal header describing driver-private state and cross-file entry points.
- Key symbols: `struct octeon_ethernet` (port, queue, FAU base, mode, PHY mode, TX free lists, cached link state, periodic work, OF node) plus prototypes for all common/mode-specific helpers.
- Dependencies/integration: includes real Octeon headers under `CONFIG_CAVIUM_OCTEON_SOC`, otherwise falls back to `octeon-stubs.h` for build coverage.
- Study notes: `cvm_oct_device[]`, `pow_*` globals, and `rx_napi_weight` are shared driver state exported through this header.

## `sources/bpf-next/drivers/staging/octeon/octeon-stubs.h`
- Purpose: compile-test stub layer providing Octeon types, constants, unions, macros, and no-op helper functions when real SOC support is absent.
- Key symbols: many `CVMX_*` constants/register macros, union definitions for WQE/buffer/link/register layouts, and stubbed helpers like `cvmx_read_csr()`, `cvmx_pko_send_packet_finish()`, `cvmx_pow_work_request_sync()`.
- Dependencies/integration: enabled by the `#else` path in `octeon-ethernet.h`, allowing the driver to build under `COMPILE_TEST`.
- Risks: behavior is intentionally fake; any runtime assumptions are meaningless in this mode. It is only useful for type-checking and keeping code buildable outside Octeon.
- Study notes: many stubs return zero or trivial values, which can expose dead-code assumptions during compile-only review.

## `sources/bpf-next/drivers/staging/rtl8723bs/Kconfig`
- Purpose: Kconfig entry for the Realtek RTL8723BS SDIO WLAN driver.
- Key config: `CONFIG_RTL8723BS` is module-only (`depends on m`), depends on `WLAN`, `MMC`, `CFG80211`, and selects crypto helper libraries.
- Integration: controls build of monolithic `r8723bs` module.
- Study notes: help text scopes usage to common Atom/ARM devices with this SDIO part.

## `sources/bpf-next/drivers/staging/rtl8723bs/Makefile`
- Purpose: build manifest for the large `r8723bs` module.
- Key config: `r8723bs-y` aggregates core, HAL, and OS-dependent translation units; `ccflags-y` adds `include` and `hal` include paths.
- Integration: indicates a layered but non-modular internal architecture: core MAC/MLME, HAL/ODM/firmware glue, and cfg80211/SDIO Linux adaptation.
- Study notes: the provided subset only includes `core/rtw_ap.c` and `core/rtw_btcoex.c`, but the Makefile shows their broader context.

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_ap.c`
- Purpose: AP-mode control plane for RTL8723BS: AP startup/shutdown, beacon composition/update, station lifecycle, ACL management, security key programming, HT/WMM capability handling, and keep-alive/aging.
- Key symbols: `start_ap_mode()/stop_ap_mode()`, `start_bss_network()`, `rtw_check_beacon_data()`, `update_beacon()` and IE-specific helpers, `expire_timeout_chk()`, `update_sta_info_apmode()`, `bss_cap_update_on_sta_join()/leave()`, `ap_free_sta()`, ACL functions, key setters (`rtw_ap_set_pairwise_key`, `rtw_ap_set_group_key`, `rtw_ap_set_wep_key`).
- Dependencies/integration: deeply tied to driver-private MLME, STA, security, HAL, and command subsystems; AP startup eventually issues `rtw_startbss_cmd()`, programs hardware registers via `rtw_hal_set_hwreg()`, and updates per-station rate adaptation.
- Risks: state machine is broad and mutable, with many counters affecting beacon IEs and HT protection mode; several helpers modify beacon IE blobs in place with manual offset arithmetic; concurrency relies on assorted spinlocks and deferred command execution. The code also contains obvious placeholders/empty helpers (`update_bcn_fixed_ie`, HT/RSN/WPA/WMM/P2P beacon update stubs).
- Study notes: `expire_timeout_chk()` shows the AP keep-alive policy, including null-data probing and PS-station TIM manipulation; `rtw_check_beacon_data()` is the main parser that turns hostapd-supplied beacon IE data into internal BSS/security/HT state before starting the AP.

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_btcoex.c`
- Purpose: thin coexistence shim between generic driver events and HAL-level Bluetooth coexistence routines.
- Key symbols: `rtw_btcoex_MediaStatusNotify()`, `rtw_btcoex_HaltNotify()`, `rtw_btcoex_RejectApAggregatedPacket()`, `rtw_btcoex_LPS_Enter()`, `rtw_btcoex_LPS_Leave()`.
- Dependencies/integration: depends on `hal_btcoex_*` APIs plus power-save and MLME internals. AP connect notification additionally triggers `HW_VAR_DL_RSVD_PAGE`.
- Risks: behavior is mostly delegated, so correctness depends on opaque HAL callbacks; power-save enter/leave directly toggles driver power state around BT coexistence policy.
- Study notes: `rtw_btcoex_RejectApAggregatedPacket()` explicitly disables ADDBA acceptance and issues `DELBA` to the current STA, showing one concrete coexistence tradeoff.
