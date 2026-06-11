## `sources/bpf-next/drivers/bluetooth/btmrvl_sdio.c`
- Purpose: Marvell BT-over-SDIO transport driver. It binds SDIO device IDs, loads helper/firmware images, moves HCI traffic over SDIO, handles suspend/resume, and exposes firmware dump data through `devcoredump`.
- Important symbols/configuration: `mem_type_mapping_tbl` drives firmware dump memory regions; `btmrvl_sdio_card_reg` tables encode chip-specific register maps; `btmrvl_sdio_device` tables map IDs to firmware paths and capabilities; `btmrvl_sdio_probe()/remove()` are the lifecycle entry points.
- Data path: RX uses `btmrvl_sdio_read_rx_len()` plus `btmrvl_sdio_card_to_host()` to read an SDIO frame, strip the 4-byte SDIO header, classify packet type, and forward into `hci_recv_frame()`. TX uses `btmrvl_sdio_host_to_card()` with DMA-aligned bounce buffers when needed.
- Firmware/control path: `btmrvl_sdio_download_helper()` and `btmrvl_sdio_download_fw_w_helper()` implement the staged boot protocol; `btmrvl_sdio_verify_fw_download()` waits for `FIRMWARE_READY`; interrupt handling splits into read-to-clear vs write-to-clear chips via `btmrvl_sdio_interrupt()`.
- Dependencies/integration: relies on SDIO/MMC APIs, firmware loader, PM wakeup APIs, devicetree IRQ lookup, `devcoredump`, and Marvell common code from `btmrvl_drv.h` / `btmrvl_sdio.h` such as `btmrvl_add_card()`, `btmrvl_interrupt()`, `btmrvl_register_hdev()`, `btmrvl_enable_hs()`.
- Risks: `user_rmmod` and `sdio_ireg` are module-global, so state is shared across all devices; `btmrvl_sdio_probe_of()` returns `-1` for missing DT data but probe ignores that, so it behaves as “optional DT” not a hard failure; firmware download and dump flows are register/protocol fragile and depend on exact chip tables; coredump buffers are accumulated in RAM before publishing.
- Study notes: follow the sequence `register_dev -> disable ints -> download fw -> enable ints -> add_card -> register_hdev`; chip variation is almost entirely table-driven; PM wake support is split between generic SDIO host power retention and an optional platform IRQ named from DT.

## `sources/bpf-next/drivers/bluetooth/btmrvl_sdio.h`
- Purpose: shared SDIO constants and structs for the Marvell SDIO transport.
- Important symbols/configuration: `SDIO_HEADER_LEN`, `SDIO_BLOCK_SIZE`, firmware transfer sizes, interrupt/status bit definitions, `FIRMWARE_READY`, DMA alignment macros `ALIGN_SZ` / `ALIGN_ADDR`.
- Core structs: `btmrvl_sdio_card_reg` is the per-chip register layout; `btmrvl_sdio_card` is runtime state for one SDIO function; `btmrvl_sdio_device` is the probe-time descriptor chosen from the ID table.
- Dependencies/integration: consumed by `btmrvl_sdio.c`; references `struct sdio_func`, `struct btmrvl_private`, and DT wake state.
- Risks: register struct fields are optional for some chips, so callers must respect capability flags like `int_read_to_clear` and `supports_fw_dump`; `ALLOC_BUF_SIZE` is derived from HCI and command buffer assumptions and is central to RX validation.
- Study notes: the header makes the Marvell driver strongly table-driven; most chip support differences become register offsets and booleans rather than separate codepaths.

## `sources/bpf-next/drivers/bluetooth/btmtk.c`
- Purpose: shared MediaTek Bluetooth support library, mainly for USB transport but also generic firmware/coredump helpers reused by other MediaTek drivers.
- Important symbols/configuration: firmware naming helpers (`btmtk_fw_get_filename()`), two firmware download engines (`btmtk_setup_firmware()` and `btmtk_setup_firmware_79xx()`), coredump helpers (`btmtk_register_coredump()`, `btmtk_process_coredump()`), USB WMT command/event handling under `CONFIG_BT_HCIBTUSB_MTK`.
- Firmware logic: legacy downloads stream the image after skipping a 30-byte header; 79xx downloads parse `btmtk_patch_header`, `btmtk_global_desc`, and per-section `btmtk_section_map`, including MT6639-specific filtering on `dlmodecrctype`.
- USB integration role: `btmtk_usb_hci_wmt_sync()` sends vendor WMT HCI commands, polls a vendor control endpoint for WMT events, decodes operation-specific completion state, and is the backbone for setup/reset flows; `btmtk_usb_setup()` selects firmware by device ID and enables Bluetooth protocol.
- Dependencies: HCI core, firmware loader, USB control/interrupt URBs, delayed coredump helpers, `readx_poll_timeout`, and MediaTek protocol definitions from `btmtk.h`.
- Risks: WMT completion depends on sideband event polling and flag synchronization; USB autosuspend is manually pinned during WMT exchange; device-ID probing has several fallback paths including a VID/PID-based MT6639 workaround; ISO-over-interrupt support pads packets to a fixed threshold and assumes endpoint/interface discovery succeeds.
- Study notes: this file is the protocol center for MediaTek. Transport drivers mostly supply the `wmt_cmd_sync` implementation and then reuse these helpers for firmware, reset, and coredump behavior.

## `sources/bpf-next/drivers/bluetooth/btmtk.h`
- Purpose: common MediaTek Bluetooth protocol/header definitions and exported APIs.
- Important symbols/configuration: firmware path macros, WMT opcodes/status enums, MMIO/UHW register constants, ISO interface constants, coredump markers, and driver state bits like `BTMTK_TX_WAIT_VND_EVT` and `BTMTK_ISOPKT_RUNNING`.
- Protocol structs: packed WMT command/event headers, register read/write payloads, sleep/wake/SCO config payloads, and runtime container types `btmtk_coredump_info` and `btmtk_data`.
- Integration role: shared ABI between `btmtk.c`, `btmtksdio.c`, and USB callers; also provides `#if IS_ENABLED(CONFIG_BT_MTK)` stubs so callers can compile without the full implementation.
- Dependencies: HCI core, USB types, skb handling, endian helpers through the included kernel headers in users.
- Risks: many magic register addresses and opcode numbers live here, so transport code correctness depends on using the right chip family with the right helper flow; `btmtk_data` mixes transport-neutral and USB-specific fields.
- Study notes: treat this as the contract layer; the stubbed inline fallbacks show which entry points external drivers are expected to call.

## `sources/bpf-next/drivers/bluetooth/btmtksdio.c`
- Purpose: MediaTek Bluetooth-over-SDIO transport driver.
- Important symbols/configuration: `btmtksdio_data` selects firmware/chipid/runtime-PM features per device; register definitions model the MediaTek SDIO mailbox/ownership scheme; `BTMTKSDIO_*` bits track TX readiness, patch enablement, reset state, and wake handling.
- Data path: `btmtksdio_tx_packet()` prepends a MediaTek SDIO header and writes to `MTK_REG_CTDR`; `btmtksdio_rx_packet()` reads one SDIO packet from `MTK_REG_CRDR`, strips the SDIO header, trims pad bytes based on H4 packet metadata, then dispatches through `h4_recv_pkt` handlers.
- Control path: `mtk_hci_wmt_sync()` implements synchronous WMT command exchange via standard HCI traffic plus cloned vendor events; `mt76xx_setup()` and `mt79xx_setup()` reuse shared MediaTek firmware helpers from `btmtk.c`.
- Power/PM role: ownership handoff is explicit via `btmtksdio_drv_pmctrl()` and `btmtksdio_fw_pmctrl()`; runtime/system suspend call into the same ownership logic and can signal BT wakeup via `BTMTKSDIO_BT_WAKE_ENABLED`.
- Dependencies/integration: SDIO/MMC APIs, runtime PM, GPIO/DT for optional reset, HCI core, `hci_uart` receive helpers for packet metadata, and shared MediaTek code from `btmtk.h`.
- Risks: `btmtksdio_txrx_work()` loops until `int_status` clears or timeout logic triggers, and the condition is subtle; setup builds a firmware name with `btmtk_fw_get_filename()` and then immediately overwrites it with a hardcoded `snprintf()`, so the helper result is effectively ignored in that branch; reset flow manipulates PM and SDIO state while also calling `hci_reset_dev()`, which makes ordering important.
- Study notes: the key architectural idea is that SDIO transport is packet-based, but MediaTek still tunnels WMT control over normal HCI event/command flow; chip families split mainly into MT76xx vs MT79xx setup paths.

## `sources/bpf-next/drivers/bluetooth/btmtkuart.c`
- Purpose: MediaTek Bluetooth serial/serdev transport driver for both built-in SoC and standalone UART-attached devices.
- Important symbols/configuration: `BTMTKUART_*` TX/wait/wakeup bits; `BTMTKUART_FLAG_STANDALONE_HW`; STP framing via `struct mtk_stp_hdr`; DT-derived runtime/boot pinctrl, GPIO, regulator, and baud-rate settings.
- Data path: TX wraps HCI frames with an STP header/trailer in `btmtkuart_send_frame()` and sends from a workqueue; RX uses `mtk_stp_split()` to peel STP framing and then feeds H4 reassembly via `h4_recv_buf()`.
- Control/setup: `mtk_hci_wmt_sync()` mirrors the SDIO WMT event-wait model; `btmtkuart_change_baudrate()` coordinates host/device UART speed switching through `BTMTK_WMT_HIF`; `btmtkuart_setup()` optionally wakes MCUSYS, downloads firmware, enables the function, and programs low-power settings.
- Integration role: registers an `hci_dev` on the `serdev` bus, sets `set_bdaddr` to the shared MediaTek helper, and uses DT match data to choose standalone vs built-in hardware behavior.
- Dependencies: serdev, regulator, clocks, GPIO, pinctrl, runtime PM, firmware loader, HCI core, and shared MediaTek helpers from `btmtk.h`.
- Risks: STP framing state (`stp_cursor`, `stp_dlen`) is stateful across chunks and resyncs heuristically; `btmtkuart_setup()` calls `btmtkuart_change_baudrate(hdev)` without checking its return value; standalone boot sequencing depends on board wiring and DT correctness for `boot`, `reset`, and pinctrl states.
- Study notes: distinguish two hardware models early. Built-in SoC relies on runtime PM/clock gating, while standalone hardware does explicit power, boot-strap, reset, and baud-rate transitions.

## `sources/bpf-next/drivers/bluetooth/btnxpuart.c`
- Purpose: NXP Bluetooth UART/serdev driver with bootloader-driven firmware download, power-save control, independent reset handling, and firmware dump support.
- Important symbols/configuration: many firmware-name constants keyed by chip ID and secure/open loader state; TX state bits track firmware download, boot-signature check, reset, and dump progress; `ps_data` encapsulates host/device wake wiring and timers; V1/V3 bootloader packet structs define the download protocol.
- Firmware/control path: `nxp_setup()` first checks boot signature, then either assumes firmware is already running or performs download via `nxp_download_firmware()`. V1 and V3 bootloaders are handled separately by `nxp_recv_fw_req_v1()` and `nxp_recv_fw_req_v3()`, including timeout/baud-rate bootloader commands and CRC/offset recovery.
- Power-save logic: `ps_setup()`, `ps_init()`, `send_ps_cmd()`, `send_wakeup_method_cmd()`, and timer/workqueue helpers manage controller sleep/awake state using BREAK, DTR, RTS, or GPIO methods plus optional host-wakeup IRQ.
- Runtime integration: registers an `hci_dev` over serdev; intercepts user-issued vendor commands in `nxp_enqueue()` to keep driver state coherent; supports coredump via `hci_devcd_register()` and ACL-framed firmware dump chunks.
- Dependencies: serdev, firmware loader, CRC8/CRC32, GPIO/IRQ/reset/regulator subsystems, HCI core, and `h4_recv_buf()` packet parsing.
- Risks: the driver is highly stateful and multiplexes normal HCI, bootloader traffic, reset recovery, and coredump traffic on one UART; several flows depend on side effects from receive handlers waking wait queues; firmware-name override from DT only applies to non-helper downloads; power-save command interception means userspace-visible vendor commands may be consumed and resent by the driver instead of going straight through.
- Study notes: understand the receive handlers first; unlike simpler HCI UART drivers, a large part of the protocol is driven by asynchronous bootloader request packets rather than just command/response exchanges.

## `sources/bpf-next/drivers/bluetooth/btqca.c`
- Purpose: shared Qualcomm Atheros Bluetooth helper library, focused on UART firmware/NVM download and controller configuration.
- Important symbols/configuration: `qca_read_soc_version()`, `qca_uart_setup()`, `qca_download_firmware()`, `qca_tlv_check_data()`, `qca_tlv_send_segment()`, and BD-address helpers. It supports both TLV and ELF/MBN patch formats and many SoC-specific firmware naming rules.
- Firmware logic: patch/NVM files are requested, copied into mutable memory, optionally rewritten in-place (`EDL_TAG_ID_HCI`, `EDL_TAG_ID_DEEP_SLEEP`, `EDL_TAG_ID_BD_ADDR`), segmented into `MAX_SIZE_PER_TLV_SEGMENT` chunks, and sent with download-mode-dependent event expectations.
- Integration role: transport drivers call `qca_uart_setup()` after obtaining SoC version info. This function derives `rom_ver`, picks rampatch and NVM filenames, downloads both, disables SoC logging on selected chips, sets Microsoft vendor opcode where supported, issues HCI reset, optionally reads firmware build info, and validates BD-address state.
- Dependencies: HCI synchronous command helpers, firmware loader, vmalloc/vfree, and protocol definitions in `btqca.h`.
- Risks: filename selection is complex and chip-specific, with fallbacks for legacy naming; TLV parsing mutates downloaded NVM data and assumes format correctness; skipped-event download modes require synthetic command-complete injection to keep HCI flow control sane; board-ID-based filename construction is easy to misread because it changes prefixes and extension handling.
- Study notes: this file is best read in three layers: version query, firmware filename derivation, then generic segment sender. The transport-specific code mainly supplies transport to HCI and invokes these helpers.

## `sources/bpf-next/drivers/bluetooth/btqca.h`
- Purpose: protocol and API header for Qualcomm Atheros Bluetooth support.
- Important symbols/configuration: EDL opcodes/event IDs, TLV/NVM tag IDs, maximum TLV segment size, baud-rate enum, download-mode enum, SoC type enum, and helpers like `get_soc_ver`.
- Protocol structs: `qca_fw_config`, `edl_event_hdr`, `qca_btsoc_version`, `tlv_type_patch`, `tlv_type_nvm`, `tlv_type_hdr`, and `tlv_seg_resp`.
- Integration role: consumed by `btqca.c` and external Qualcomm transport drivers such as SMD/UART implementations; also provides `CONFIG_BT_QCA`-guarded API stubs.
- Risks: multiple protocol families are collapsed into one header, so callers must pair SoC type and file format correctly; `qca_fw_config.fwname` is only 64 bytes and all naming logic assumes that limit.
- Study notes: the enums encode most behavior switches seen in `btqca.c`; understanding `QCA_SKIP_EVT_*` and `enum qca_btsoc_type` is enough to follow most of the control flow.

## `sources/bpf-next/drivers/bluetooth/btqcomsmd.c`
- Purpose: Qualcomm Bluetooth HCI transport over QCOM WCNSS RPMSG/SMD channels.
- Important symbols/configuration: `struct btqcomsmd` holds one HCI device plus separate ACL and command RPMSG endpoints; `btqcomsmd_acl_callback()` and `btqcomsmd_cmd_callback()` convert incoming channel data into HCI ACL/event skb traffic.
- Data path: `btqcomsmd_send()` routes `HCI_ACLDATA_PKT` to the ACL endpoint and `HCI_COMMAND_PKT` to the command endpoint, updates stats, and frees skb on success.
- Setup/integration role: `btqcomsmd_probe()` opens WCNSS channels named `"APPS_RIVA_BT_ACL"` and `"APPS_RIVA_BT_CMD"`, registers an `hci_dev` on `HCI_SMD`, and uses shared QCA helpers for setup and BD address programming; `btqcomsmd_setup()` only issues HCI reset and marks BD address as non-persistent.
- Dependencies: RPMSG, Qualcomm WCNSS channel helpers, platform driver/DT matching, HCI core, and `btqca.h`.
- Risks: transport is minimal and assumes the remote side already encapsulates proper HCI payloads; `btqcomsmd_set_bdaddr()` needs an explicit sleep after `qca_set_bdaddr_rome()` because firmware becomes temporarily unresponsive.
- Study notes: this is a thin transport shim, not a firmware loader. Most chipset-specific behavior is delegated to shared QCA helpers or the remote subsystem.

## `sources/bpf-next/drivers/bluetooth/btrsi.c`
- Purpose: Bluetooth HCI glue for Redpine/RSI combo chips, attaching Bluetooth to the vendor coexistence/protocol layer.
- Important symbols/configuration: `rsi_hci_adapter` bridges `rsi_proto_ops` and `struct hci_dev`; DMA alignment/headroom constants define how much space the underlying coexistence layer needs.
- Data path: TX in `rsi_hci_send_pkt()` counts HCI stats, ensures enough headroom and 8-byte alignment, then passes the skb to `proto_ops->coex_send_pkt(..., RSI_BT_Q)`; RX in `rsi_hci_recv_pkt()` extracts packet length from the RSI frame descriptor, copies payload after `RSI_FRAME_DESC_SIZE`, sets HCI packet type from byte 14, and forwards it to `hci_recv_frame()`.
- Integration role: exported `rsi_bt_ops` gives the broader RSI stack attach/detach/recv hooks; `rsi_hci_attach()` allocates/registers the HCI device and chooses `HCI_SDIO` vs `HCI_USB` based on the host interface reported by RSI core.
- Dependencies: RSI core headers and callbacks from `net/rsi_91x.h`, HCI core, skb helpers, and alignment utilities.
- Risks: RX trusts descriptor layout and length extracted from the incoming frame; TX may reallocate and realign skb memory, so callers must not assume the original skb survives; open/close/flush are no-ops, so transport lifecycle is managed almost entirely by the parent RSI stack.
- Study notes: this file is intentionally thin. The real transport, power, and coexistence policy live in the RSI core; this layer only adapts that stack to the Bluetooth HCI API.
