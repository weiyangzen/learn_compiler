## `sources/bpf-next/drivers/net/wireless/marvell/libertas/host.h`
- Purpose: central firmware/host ABI header for the classic Libertas driver; it defines command IDs, event codes, power-save actions, and the packed request/response layouts exchanged with firmware.
- Key symbols: `CMD_*` command IDs, `CMD_RET(cmd)` plus `CMD_RET_802_11_ASSOCIATE` exception, MAC/event bitfields, mesh action enums, and the core wire structs `txpd`, `rxpd`, `cmd_header`, `enc_key`, and many `cmd_ds_*` payloads.
- Dependencies/integration: includes `types.h` and `defs.h`; used by transport drivers (`if_sdio.c`, `if_spi.c`, `if_usb.c`), RX/TX paths, mesh support, and command submission code.
- Risks/study notes: nearly every struct is `__packed` and endian-annotated, so layout is firmware-visible ABI; flexible-array members (`iebuf[]`, `tlvbuffer[]`, etc.) require careful size handling; `adhoc_bssdesc` explicitly must not change; several buffers are heuristic-sized (`tlv[128]`, `data[128]`) and could be tight for newer firmware variants.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_sdio.c`
- Purpose: SDIO transport implementation for Libertas, covering probe/remove, power-on/off, firmware download, interrupt handling, and packet movement between firmware and the core driver.
- Key symbols: `if_sdio_card`, `if_sdio_packet`, `fw_table`, `if_sdio_card_to_host()`, `if_sdio_host_to_card()`, `if_sdio_prog_helper()`, `if_sdio_prog_real()`, `if_sdio_finish_power_on()`, suspend/resume hooks, and `user_rmmod` for SD8688 shutdown behavior.
- Dependencies/integration: depends on Linux SDIO/MMC/PM APIs and `host.h`/`if_sdio.h`; binds transport callbacks into `struct lbs_private` (`hw_host_to_card`, deep-sleep hooks, reset, power save/restore) and feeds RX/events/command responses to `lbs_process_rxed_packet()`, `lbs_queue_event()`, and `lbs_notify_command_response()`.
- Risks/study notes: code is timing- and controller-sensitive, with repeated comments that transfers must occur in a single transaction and often be block-aligned; firmware-presence detection for 8686 is heuristic rather than exact; async firmware loading finishes in a callback; `wait_event(card->pwron_waitq, priv->fw_ready)` assumes `fw_ready` will eventually flip; reset/remove paths are concurrency-heavy.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_sdio.h`
- Purpose: register map and bit definitions for the Libertas SDIO function.
- Key symbols: register offsets like `IF_SDIO_IOPORT`, `IF_SDIO_STATUS`, `IF_SDIO_SCRATCH`, `IF_SDIO_FW_STATUS`, interrupt bits `IF_SDIO_H_INT_*`, firmware OK magic `IF_SDIO_FIRMWARE_OK`, and wakeup control bits `CONFIGURATION_REG` / `HOST_POWER_UP`.
- Dependencies/integration: consumed almost entirely by `if_sdio.c`; values map directly to card register semantics and firmware boot/status handling.
- Risks/study notes: these constants are hardware ABI; mistakes in status/interrupt bits or scratch-register selection would break boot, RX length decoding, or wakeup.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_spi.c`
- Purpose: SPI transport driver, including the SPU register protocol, firmware helper/main download, interrupt-driven packet servicing, and suspend/resume handling.
- Key symbols: `if_spi_card`, `if_spi_packet`, low-level `spu_*` helpers, `spu_init()`, `if_spi_prog_helper_firmware()`, `if_spi_prog_main_firmware()`, `if_spi_c2h_cmd()`, `if_spi_c2h_data()`, `if_spi_h2c()`, and `if_spi_host_to_card_worker()`.
- Dependencies/integration: relies on `linux/spi/libertas_spi.h`, `if_spi.h`, firmware-loading helpers, and core callbacks like `lbs_add_card()`, `lbs_process_rxed_packet()`, `lbs_host_to_card_done()`, `lbs_queue_event()`, `lbs_suspend()`, and `lbs_resume()`.
- Risks/study notes: transport is highly timing-sensitive, with jiffy-based spacing, dummy-clock vs timed-delay modes, and 16-bit/even-length SPI transfer constraints; command/data transmission is serialized through a worker and software queues; PS-mode handling includes a documented workaround where TX-ready substitutes for CMD-ready.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_spi.h`
- Purpose: SPI/SPU register definitions, interrupt masks, bus-mode flags, and firmware-loader constants for the SPI transport.
- Key symbols: `IF_SPI_*` register offsets, `IF_SPI_HIST_*`/`HISM_*`/`CIC_*` interrupt bits, `IF_SPI_BUS_MODE_*`, `HELPER_FW_LOAD_CHUNK_SZ`, `SUCCESSFUL_FW_DOWNLOAD_MAGIC`, and device-ID extraction macros.
- Dependencies/integration: used by `if_spi.c`; values encode the on-wire SPI control protocol and firmware-download handshake.
- Risks/study notes: register meanings are transport ABI; bus-mode flags and delay-register interpretation are especially important because `if_spi.c` switches modes dynamically after probing delay capabilities.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_usb.c`
- Purpose: USB transport driver for classic Libertas, handling endpoint setup, firmware boot/download, bulk RX/TX URBs, event/command/data demux, device reset, and PM.
- Key symbols: firmware `fw_table`, `if_usb_card` helpers, `if_usb_receive()`, `if_usb_receive_fwload()`, `if_usb_send_fw_pkt()`, `usb_tx_block()`, `if_usb_host_to_card()`, `check_fwfile_format()`, `if_usb_prog_firmware()`, and `if_usb_setup_firmware()`.
- Dependencies/integration: uses Linux USB APIs plus `host.h`, `cmd.h`, and core hooks such as `lbs_add_card()`, `lbs_start_card()`, `lbs_process_rxed_packet()`, `lbs_notify_command_response()`, `lbs_queue_event()`, `lbs_send_tx_feedback()`, `lbs_suspend()`, and `lbs_resume()`.
- Risks/study notes: firmware loading is stateful and retry-heavy, with timer-based completion and CRC retry logic; `static int reset_count = 10` in `if_usb_prog_firmware()` is process-wide state, not per-device; TX path allows only one anchored TX URB at a time; event packets overload upper bits for TX feedback.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_usb.h`
- Purpose: USB transport protocol header defining packet type tags, bootloader commands/responses, firmware block headers, and the per-device `if_usb_card` state.
- Key symbols: `CMD_TYPE_REQUEST/DATA/INDICATION`, `BOOT_CMD_*`, `bootcmd`, `bootcmdresp`, `if_usb_card`, `fwheader`, `fwdata`, `fwsyncheader`, `FW_HAS_DATA_TO_RECV`, and `FW_HAS_LAST_BLOCK`.
- Dependencies/integration: shared by `if_usb.c`; structures describe bootloader-visible message layouts and driver firmware-download bookkeeping.
- Risks/study notes: boot/firmware structs are binary protocol ABI; `if_usb_card` mixes transport state, firmware-download state, and runtime URB state, so teardown ordering matters.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/main.c`
- Purpose: core Libertas driver runtime for the classic stack: netdev lifecycle, main thread scheduling, command/event/TX coordination, firmware setup, suspend/resume, and card add/remove.
- Key symbols: module params `lbs_debug` and `libertas_disablemesh`, global `confirm_sleep`, `lbs_thread()`, `lbs_start_iface()`, `lbs_stop_iface()`, `lbs_host_to_card_done()`, `lbs_update_mcast()`, `lbs_setup_firmware()`, `lbs_add_card()`, `lbs_remove_card()`, `lbs_start_card()`, `lbs_stop_card()`, `lbs_queue_event()`, and `lbs_notify_command_response()`.
- Dependencies/integration: depends on command, cfg80211, mesh, debugfs, and transport-provided callbacks inside `struct lbs_private`; every transport eventually feeds command responses/events/TX completion into this file’s state machine.
- Risks/study notes: concurrency is central here, especially `driver_lock`, `waitq`, response double-buffering (`resp_idx`/`resp_len[]`), and `tx_pending_len`; the main thread gates all forward progress on flags like `fw_ready`, `dnld_sent`, PS state, and command timeout state; multicast updates and interface stop paths intentionally wait for command queues to drain.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/mesh.c`
- Purpose: mesh-mode support for classic Libertas, including firmware mesh command wrappers, mesh virtual netdev lifecycle, sysfs configuration, and mesh-specific RX/TX steering and ethtool stats.
- Key symbols: `lbs_mesh_access()`, `lbs_mesh_config_send()`, `lbs_mesh_config()`, `lbs_init_mesh()`, `lbs_start_mesh()`, `lbs_add_mesh()`, `lbs_remove_mesh()`, `lbs_mesh_set_dev()`, `lbs_mesh_set_txpd()`, and sysfs attributes like `lbs_mesh`, `anycast_mask`, `bootflag`, `mesh_id`, `protocol_id`.
- Dependencies/integration: consumes mesh-related ABI from `host.h`/`types.h`; hooks into core lifecycle from `main.c`; mesh RX/TX helpers are called from `rx.c` and `tx.c`.
- Risks/study notes: firmware capability/TLV detection is heuristic and version-dependent (`TLV_TYPE_OLD_MESH_ID` vs `TLV_TYPE_MESH_ID`); many sysfs setters rebuild full mesh IE state before sending; persistent config is guarded by `FW_CAPINFO_PERSISTENT_CONFIG`, so behavior differs sharply by firmware.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/mesh.h`
- Purpose: mesh public interface for the classic driver, with real declarations under `CONFIG_LIBERTAS_MESH` and no-op stubs otherwise.
- Key symbols: `lbs_init_mesh()`, `lbs_start_mesh()`, `lbs_remove_mesh()`, `lbs_mesh_set_channel()`, `lbs_mesh_set_dev()`, `lbs_mesh_set_txpd()`, and `lbs_mesh_activated()`.
- Dependencies/integration: included by core, RX, and TX files; provides compile-time feature gating without scattering `#ifdef` logic.
- Risks/study notes: the stubbed branch changes behavior materially at build time; callers rely on these helpers being cheap and side-effect free when mesh is disabled.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/radiotap.h`
- Purpose: defines compact radiotap headers used by Libertas monitor-mode RX/TX paths.
- Key symbols: `tx_radiotap_hdr`, `rx_radiotap_hdr`, `TX_RADIOTAP_PRESENT`, `RX_RADIOTAP_PRESENT`, and local IEEE 802.11 frame-control masks.
- Dependencies/integration: used by `rx.c` and `tx.c` when the interface type is `NL80211_IFTYPE_MONITOR`.
- Risks/study notes: structs are `__packed` and assumed to match skb layout exactly; present masks only advertise a small subset of radiotap fields, so monitor-mode tooling should not expect richer metadata.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/rx.c`
- Purpose: receive-side packet processing for classic Libertas, including normal Ethernet decapsulation and monitor-mode radiotap wrapping.
- Key symbols: `lbs_process_rxed_packet()`, `process_rxed_802_11_packet()`, `convert_mv_rate_to_radiotap()`, and local header structs `eth803hdr`, `rfc1042hdr`, `rxpackethdr`, `rx80211packethdr`.
- Dependencies/integration: consumes `struct rxpd` from `host.h`, mesh routing from `mesh.h`, and radiotap definitions from `radiotap.h`; called by all transports when data packets arrive.
- Risks/study notes: RX parsing trusts firmware-provided `pkt_ptr` enough to do pointer arithmetic after only coarse length checks; RFC1042/SNAP frames are rewritten in place into Ethernet II; monitor-mode signal strength is computed as `snr + nf` without extra interpretation.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/tx.c`
- Purpose: transmit-side packet preparation for classic Libertas, including `txpd` construction, monitor-mode radiotap interpretation, and TX feedback echoing.
- Key symbols: `lbs_hard_start_xmit()`, `lbs_send_tx_feedback()`, `convert_radiotap_rate_to_mv()`, and `struct txpd` use from `host.h`.
- Dependencies/integration: writes into `priv->tx_pending_buf` for the main thread in `main.c`; mesh-specific TX decoration is delegated to `lbs_mesh_set_txpd()`.
- Risks/study notes: only one pending packet is buffered in core state, so simultaneous mesh/normal TX can return `NETDEV_TX_BUSY`; monitor mode assumes a fixed `tx_radiotap_hdr` at skb head and extracts destination MAC from a fixed 802.11 header offset.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/types.h`
- Purpose: shared protocol/type definitions for IEs and TLVs used by classic Libertas commands, scans, thresholds, LED config, and mesh config.
- Key symbols: IEEE IE structs, `mrvl_ie_header`, TLV type constants (`TLV_TYPE_*`), channel-scan structures, RSN/auth/power/threshold TLVs, and mesh IE/default structs.
- Dependencies/integration: included by `host.h`; its layouts feed directly into command payloads in the core, mesh, and transport layers.
- Risks/study notes: this is wire-format ABI; many structs use flexible-array members and `__packed`; TLV numeric IDs are firmware contract points, including the mesh split between `TLV_TYPE_MESH_ID` and `TLV_TYPE_OLD_MESH_ID`.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/Kconfig`
- Purpose: Kconfig entry points for the thinfirm variant of Libertas and its USB transport.
- Key symbols/configuration: `LIBERTAS_THINFIRM`, `LIBERTAS_THINFIRM_DEBUG`, and `LIBERTAS_THINFIRM_USB`; `LIBERTAS_THINFIRM` depends on `MAC80211` and selects `FW_LOADER`.
- Dependencies/integration: controls whether the `libertas_tf` objects and USB transport are built; debug output in `deb_defs.h` is gated by `CONFIG_LIBERTAS_THINFIRM_DEBUG`.
- Risks/study notes: thinfirm is a distinct stack from classic Libertas, so enabling it does not imply reuse of cfg80211/netdev behavior from the non-thinfirm code shown above.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/Makefile`
- Purpose: object composition for the thinfirm modules.
- Key symbols/configuration: `libertas_tf-objs := main.o cmd.o`, `libertas_tf_usb-objs += if_usb.o`, and `obj-$(CONFIG_...)` rules.
- Dependencies/integration: ties Kconfig selections to kernel build outputs `libertas_tf.o` and `libertas_tf_usb.o`.
- Risks/study notes: only `main.o`/`cmd.o` and optional USB transport are listed here in the visible subset, so any missing functionality would have to come from headers or unseen objects outside this prompt.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/cmd.c`
- Purpose: command engine and selected firmware-control helpers for the thinfirm driver.
- Key symbols: region/channel tables, `lbtf_cmd_copyback()`, `lbtf_update_hw_spec()`, `lbtf_set_channel()`, `lbtf_beacon_set()`, `lbtf_beacon_ctrl()`, command-queue helpers (`lbtf_queue_cmd()`, `lbtf_submit_command()`, `lbtf_execute_next_command()`), `__lbtf_cmd_async()`, `__lbtf_cmd()`, and `lbtf_process_rx_command()`.
- Dependencies/integration: depends on `libertas_tf.h` types and ops, especially `priv->ops->hw_host_to_card`; integrates with the thinfirm worker/timer model via command queues, `command_timer`, and `cmd_work`.
- Risks/study notes: response processing validates both sequence number and `CMD_RET(curcmd)` and treats firmware result `0x0004` as retry-by-timeout; region code is explicitly clamped to 8 bits due buggy firmware; partial allocation failure in `lbtf_allocate_cmd_buffer()` is not cleaned up in the visible function.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/deb_defs.h`
- Purpose: debug flag definitions and logging macros for the thinfirm stack.
- Key symbols: `LBTF_DEB_*` bitmask groups, `lbtf_debug`, `LBTF_DEB_LL`, per-subsystem wrappers like `lbtf_deb_cmd()`, and `lbtf_deb_hex()`.
- Dependencies/integration: `CONFIG_LIBERTAS_THINFIRM_DEBUG` enables `DEBUG`/`PROC_DEBUG`; all thinfirm source files use these macros for conditional tracing.
- Risks/study notes: debug behavior is compile- and runtime-gated; `lbtf_deb_hex()` builds a prefix string but passes `prompt` to `print_hex_dump_bytes()`, so the local `newprompt` buffer is unused.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/if_usb.c`
- Purpose: USB transport for the thinfirm stack, including bootloader firmware download, normal bulk RX/TX, and integration with thinfirm ops.
- Key symbols: module param `fw_name`, `if_usb_ops`, `if_usb_probe()`, `if_usb_host_to_card()`, `if_usb_send_fw_pkt()`, `if_usb_receive()`, `if_usb_receive_fwload()`, `if_usb_prog_firmware()`, and `if_usb_reset_device()`.
- Dependencies/integration: uses thinfirm core APIs (`lbtf_add_card()`, `lbtf_remove_card()`, `lbtf_cmd_with_response()`, `lbtf_rx()`, `lbtf_cmd_response_rx()`, `lbtf_send_tx_feedback()`), plus wire constants from `if_usb.h`.
- Risks/study notes: probe collapses many error paths to `-ENOMEM`, obscuring true failure causes; `static int reset_count = 10` in firmware programming is shared across invocations; `if_usb_setup_firmware()` is called after `release_fw:` regardless of whether programming actually succeeded, so setup work can run after failure paths visible here.

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/if_usb.h`
- Purpose: thinfirm USB transport protocol definitions and per-device state.
- Key symbols: same message-type tags and boot command constants as classic USB, plus thinfirm-specific `if_usb_card` fields (`cmd_urb`, firmware state, timeout waitqueue), `fwheader`, `fwdata`, and `fwsyncheader`.
- Dependencies/integration: used by `libertas_tf/if_usb.c`; defines the bootloader-visible and runtime-visible state carried by the thinfirm USB path.
- Risks/study notes: protocol structs are part of the firmware download ABI; unlike the classic USB path, this transport separates command and data URBs explicitly via `cmd_urb` and `tx_urb`, which changes concurrency assumptions.
