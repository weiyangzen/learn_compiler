## `sources/bpf-next/drivers/nfc/nfcmrvl/fw_dnld.c`
- Purpose: transport-agnostic firmware download state machine for Marvell NCI controllers. It drives reset/init/config/logical-connection setup, pushes helper/firmware chunks, then boots back into normal NCI mode.
- Important symbols: `FW_DNLD_TIMEOUT`, `STATE_*`, `SUBSTATE_*`, fixed response patterns like `nci_pattern_core_reset_ntf`, and helpers such as `alloc_lc_skb()`, `fw_dnld_over()`, `process_state_*()`.
- Dependencies: Linux firmware API, NCI core (`nci_send_cmd`, `nci_send_frame`, `nci_skb_alloc`), `nfcmrvl_private`, transport callback `if_ops->nci_update_config()`, and reset/halt helpers from the common driver.
- Integration role: receives raw frames via `nfcmrvl_fw_dnld_recv_frame()`, queues them to a dedicated workqueue, and reports completion through `nfc_fw_download_done()`. It is entered from `nfcmrvl_fw_dnld_start()` and temporarily owns RX handling while `fw_download_in_progress` is set.
- Risks: firmware header validation is shallow (`magic` and `phy` only); chunk offsets/lengths are later trusted. `process_state_init()` and `process_state_open_lc()` use `>= skb->len` length tests, which look like off-by-one rejects on exact-length packets. `process_state_fw_dnld()` accesses `skb->data[0]` before proving post-pull length is nonzero, and it never bounds-checks requested chunk sizes against the firmware image.
- Study notes: the BootROM speaks a small helper protocol over a proprietary logical connection (`NCI_CORE_LC_CONNID_PROP_FW_DL`), not plain firmware blobs. The driver can stage an optional helper first, then wait for another reset notification and repeat for the real firmware.

## `sources/bpf-next/drivers/nfc/nfcmrvl/fw_dnld.h`
- Purpose: shared firmware-download ABI and runtime state for the Marvell driver family.
- Important symbols/config: on-disk magic `NFCMRVL_FW_MAGIC`, helper protocol constants (`HELPER_CMD_PACKET_FORMAT`, `HELPER_ACK_PACKET_FORMAT`), packed config structs per PHY, top-level firmware header `struct nfcmrvl_fw`, and runtime context `struct nfcmrvl_fw_dnld`.
- Dependencies: Linux workqueue/timer/SKB infrastructure and NFC firmware-name sizing.
- Integration role: defines the file layout consumed by `fw_dnld.c` and the `priv->fw_dnld` state embedded in `struct nfcmrvl_private`.
- Risks: the packed firmware structs have no explicit endian annotations, so the format is implicitly host-/protocol-endian aware. The union field `void *config` inside an on-disk structure is unusual; it is only used as a typed view, but it makes the ABI look pointer-shaped even though the serialized bytes are really transport configs.
- Study notes: `bootrom`, `helper`, and `firmware` all share the same `nfcmrvl_fw_binary_config` layout, letting the downloader switch transport parameters between stages.

## `sources/bpf-next/drivers/nfc/nfcmrvl/i2c.c`
- Purpose: I2C transport implementation for Marvell NCI devices.
- Important symbols: `struct nfcmrvl_i2c_drv_data`, `nfcmrvl_i2c_read()`, threaded IRQ handler `nfcmrvl_i2c_int_irq_thread_fn()`, and `i2c_ops`.
- Dependencies: Linux I2C and IRQ APIs, NCI header definitions, and the common Marvell core via `nfcmrvl_nci_register_dev()` / `nfcmrvl_nci_recv_frame()`.
- Integration role: exposes open/close/send/update_config callbacks to the common core, parses DT IRQ polarity (`i2c-int-falling`), and marks `support_fw_dnld = true`.
- Risks: `nci_update_config` is a no-op, so firmware HI-config updates do not alter host-side I2C behavior. RX trusts `nci_hdr.plen` once the 3-byte header is read. Fatal `-EREMOTEIO` is sticky through `NFCMRVL_PHY_ERROR`.
- Study notes: send retries once after `-EREMOTEIO`, assuming the chip may have been asleep. This transport has no explicit power sequencing beyond the optional reset GPIO managed in common code.

## `sources/bpf-next/drivers/nfc/nfcmrvl/main.c`
- Purpose: common Marvell NCI glue shared by UART/I2C/SPI/USB transports.
- Important symbols: `nfcmrvl_nci_ops`, `nfcmrvl_nci_register_dev()`, `nfcmrvl_nci_unregister_dev()`, `nfcmrvl_nci_recv_frame()`, `nfcmrvl_chip_reset()`, `nfcmrvl_chip_halt()`.
- Dependencies: NCI core allocation/registration, GPIO reset handling, firmware downloader init/deinit, and transport `if_ops`.
- Integration role: owns `struct nfcmrvl_private`, allocates the `nci_dev`, sets transport headroom/tailroom, wraps outgoing packets with the optional HCI mux header, and dispatches incoming frames either to the firmware-downloader path or normal NCI receive path.
- Risks: unregister calls `nci_unregister_device()` before checking `fw_download_in_progress`; the object is still used afterward, so ordering matters. HCI-mux stripping is purely pattern-based and drops non-NFC HCI packets. Reset-GPIO acquisition failures are logged but not fatal.
- Study notes: the common setup sets `NFCMRVL_PB_BAIL_OUT` in `setup()`, and SPI gets extra headroom/tailroom because its transport appends framing outside the NCI payload.

## `sources/bpf-next/drivers/nfc/nfcmrvl/nfcmrvl.h`
- Purpose: Marvell driver-wide constants, shared structs, and transport callback contract.
- Important symbols/config: private flag bits, proprietary NCI parameter IDs (`NFCMRVL_PROP_REF_CLOCK`, `NFCMRVL_PROP_SET_HI_CONFIG`), HCI mux constants, `enum nfcmrvl_phy`, `struct nfcmrvl_platform_data`, `struct nfcmrvl_private`, `struct nfcmrvl_if_ops`.
- Dependencies: `fw_dnld.h`, GPIO descriptors, NCI/NFC types.
- Integration role: defines the interface between transport files and the common core/firmware downloader.
- Risks: transport callbacks must agree on framing/headroom and on the exact type expected by `nci_update_config()`. The same `config` structure mixes generic, UART, and I2C-specific fields, so partially initialized platform data can matter.
- Study notes: `support_fw_dnld` is per-transport, not per-chip family; USB disables it explicitly while other phies enable it.

## `sources/bpf-next/drivers/nfc/nfcmrvl/spi.c`
- Purpose: SPI transport for Marvell NCI devices, layered on Linux `nci_spi`.
- Important symbols: `struct nfcmrvl_spi_drv_data`, `SPI_WAIT_HANDSHAKE`, IRQ handler `nfcmrvl_spi_int_irq_thread_fn()`, send path `nfcmrvl_spi_nci_send()`, and `nfcmrvl_spi_nci_update_config()`.
- Dependencies: SPI core, `nci_spi_allocate_spi()`, `nci_spi_read()`, `nci_spi_send()`, and the common Marvell core.
- Integration role: waits for a GPIO/IRQ-based handshake before transmission, appends a dummy byte to every TX frame, and updates SPI clock from firmware config via `xfer_speed_hz`.
- Risks: `nci_spi_allocate_spi()` is not checked for failure before later use. No explicit free of `nci_spi` is visible in remove. The handshake bit lives in local `drv_data->flags`, separate from common driver flags.
- Study notes: firmware download is enabled here, so `fw_dnld.c` can retune SPI speed after helper/firmware boot stages.

## `sources/bpf-next/drivers/nfc/nfcmrvl/uart.c`
- Purpose: UART transport integration through the generic `nci_uart` framework.
- Important symbols: module params `hci_muxed`, `flow_control`, `break_control`; `uart_ops`; DT parser `nfcmrvl_uart_parse_dt()`; and NCI-UART callbacks `nfcmrvl_nci_uart_*`.
- Dependencies: `nci_uart`, tty break control, DT child-node lookup, and the common Marvell core.
- Integration role: creates/registers the Marvell NCI device when the UART line discipline opens, updates baud/flow control from firmware config, and optionally toggles BREAK around transmissions for power management.
- Risks: open/close are no-ops at the transport layer. DT parsing looks for a specific compatible child node beneath the serial parent, so nonmatching layouts fall back to module params. BREAK control is skipped during firmware download and depends on `tty->ops->break_ctl`.
- Study notes: `nci_uart_set_config()` is fed `le32_to_cpu(config->baudrate)`, which shows the firmware blob stores UART speed little-endian.

## `sources/bpf-next/drivers/nfc/nfcmrvl/usb.c`
- Purpose: USB transport for Marvell NCI devices with autosuspend-aware bulk I/O.
- Important symbols: `struct nfcmrvl_usb_drv_data`, `tx_anchor`/`bulk_anchor`/`deferred`, `nfcmrvl_submit_bulk_urb()`, `nfcmrvl_usb_nci_open/close/send()`, suspend/resume helpers.
- Dependencies: USB bulk URBs, autosuspend PM, common Marvell core, and NCI RX/TX dispatch.
- Integration role: submits persistent bulk-in URBs, sends bulk-out URBs, defers TX during suspend, and disables firmware download support.
- Risks: `nfcmrvl_bulk_complete()` and resume path test `NFCMRVL_NCI_RUNNING` against `drv_data->flags`, but that bit is managed on `priv->flags` elsewhere; this looks like a likely flag-space bug that can suppress RX resubmission/resume logic. Several URB completion paths manually free `setup_packet` even though no setup packet is populated. Deferred URB playback during resume is sensitive to `tx_in_flight` accounting.
- Study notes: unlike the other transports, USB does not implement `nci_update_config()`, so firmware-driven transport retuning is not part of this path.

## `sources/bpf-next/drivers/nfc/nfcsim.c`
- Purpose: in-kernel NFC digital-device simulator that creates two linked virtual peers.
- Important symbols: `struct nfcsim`, `struct nfcsim_link`, `nfcsim_send()`, `nfcsim_link_recv_skb()`, `nfcsim_digital_ops`, and debugfs `dropframe`.
- Dependencies: NFC digital core (`nfc_digital_allocate_device`), workqueues/delayed work, wait queues, debugfs, and random-byte generation.
- Integration role: models initiator/target exchanges by storing an SKB on one link and waking the peer after a small randomized delay; exports two registered digital devices (`dev0`, `dev1`).
- Risks: mode/rf_tech matching is coarse and failure returns `-EINVAL`, so debugging protocol mismatches depends on callers interpreting errors. Synchronization uses a simple `cond` flag plus wait queue; correctness assumes single outstanding frame semantics. Exit path assumes both devices were created.
- Study notes: only `NFC_PROTO_NFC_DEP_MASK` is registered. `dropframe` is a useful fault-injection knob for exercising retry/timeout paths.

## `sources/bpf-next/drivers/nfc/nxp-nci/Kconfig`
- Purpose: build-time configuration for the NXP NCI core and its I2C transport.
- Important symbols/config: `CONFIG_NFC_NXP_NCI` depends on `NFC_NCI`; `CONFIG_NFC_NXP_NCI_I2C` depends on the core plus `I2C`.
- Dependencies: kernel Kconfig infra and the generic NFC NCI stack.
- Integration role: controls whether `nxp_nci` and `nxp_nci_i2c` objects are built.
- Risks: none in code logic, but the help text makes clear this stack is kernel-NCI based and incompatible with NXP’s userspace `libnfc`.
- Study notes: there is no USB/UART stanza in this subset; only the generic core and I2C transport are present.

## `sources/bpf-next/drivers/nfc/nxp-nci/Makefile`
- Purpose: object composition for the NXP NCI driver.
- Important symbols/config: `nxp-nci-objs = core.o firmware.o`, `nxp-nci_i2c-objs = i2c.o`.
- Dependencies: corresponding Kconfig symbols.
- Integration role: splits the stack into a reusable core plus a separate transport module.
- Risks: none beyond build wiring.
- Study notes: firmware download logic is part of the core module, not transport-specific.

## `sources/bpf-next/drivers/nfc/nxp-nci/core.c`
- Purpose: generic NXP NCI core that binds a transport-specific PHY to the Linux NCI subsystem.
- Important symbols: `NXP_NCI_HDR_LEN`, protocol mask `NXP_NCI_NFC_PROTOCOLS`, mode-changing ops `nxp_nci_open/close/send()`, notification handlers for PLL unlock and TXLDO failure, `nxp_nci_probe()/remove()`.
- Dependencies: NCI core, transport `nxp_nci_phy_ops`, and firmware worker state from `nxp-nci.h`.
- Integration role: allocates/registers `nci_dev`, tracks cold/NCI/FW mode, exposes firmware download through `nxp_nci_fw_download`, and passes transport reads/writes through the NCI stack.
- Risks: `nxp_nci_open()` and `nxp_nci_close()` update `info->mode` unconditionally even if `phy_ops->set_mode()` fails, which can leave software state inconsistent with hardware state. Removal special-cases in-progress firmware work and forces completion.
- Study notes: `core_ops` only installs two vendor-specific notifications, both surfaced as diagnostic errors rather than recovery actions.

## `sources/bpf-next/drivers/nfc/nxp-nci/firmware.c`
- Purpose: NXP firmware-download engine for the generic NCI core.
- Important symbols: firmware command/result constants, `nxp_nci_fw_crc()`, `nxp_nci_fw_send_chunk()`, `nxp_nci_fw_send()`, `nxp_nci_fw_work()`, `nxp_nci_fw_recv_frame()`.
- Dependencies: request_firmware/release_firmware, transport `set_mode`/`write`, workqueue scheduling from `nxp_nci_info`, and completions for command-response waits.
- Integration role: parses big-endian frame headers from the firmware image, chunks them to PHY `max_payload`, waits for firmware responses with CRC/status checking, and reports completion through `nfc_fw_download_done()`.
- Risks: wait handling treats only timeout (`0`) as failure; an interrupted wait (`< 0`) falls through as success. File validation is limited to per-frame length checks, so malformed images can still drive confusing state transitions. Completion reports `(u32)-result`, which matches NFC FW API expectations but obscures signed errno flow.
- Study notes: a RESET firmware command is special-cased to reschedule work without waiting for a reply, matching bootloader behavior.

## `sources/bpf-next/drivers/nfc/nxp-nci/i2c.c`
- Purpose: I2C PHY for the NXP NCI core, including firmware mode switching.
- Important symbols: `struct nxp_nci_i2c_phy`, `nxp_nci_i2c_set_mode()`, `nxp_nci_i2c_write()`, dual read paths `nxp_nci_i2c_fw_read()` / `nxp_nci_i2c_nci_read()`, threaded IRQ handler.
- Dependencies: I2C, GPIO descriptors, ACPI GPIO mapping, NCI core, and the NXP firmware receive path.
- Integration role: toggles `enable` and `firmware` GPIOs to enter cold/NCI/FW modes, serializes IRQ-driven reads under `info_lock`, and routes frames either to `nci_recv_frame()` or `nxp_nci_fw_recv_frame()`.
- Risks: `gpiod_fw` is acquired with `devm_gpiod_get_optional()` but `nxp_nci_i2c_set_mode()` unconditionally calls `gpiod_set_value_cansleep()` on it; absence of the firmware GPIO can therefore break mode changes. A `hard_fault` sticks until returning to cold mode. `request_threaded_irq()` is unmanaged while most other resources are devm-managed.
- Study notes: `NXP_NCI_I2C_MAX_PAYLOAD` is just 32 bytes, so the firmware path depends on aggressive chunking in `firmware.c`.

## `sources/bpf-next/drivers/nfc/nxp-nci/nxp-nci.h`
- Purpose: shared declarations for the NXP NCI core, PHY contract, and firmware state.
- Important symbols/config: firmware framing constants (`NXP_NCI_FW_HDR_LEN`, `NXP_NCI_FW_CRC_LEN`, `NXP_NCI_FW_FRAME_LEN_MASK`), `enum nxp_nci_mode`, `struct nxp_nci_phy_ops`, `struct nxp_nci_fw_info`, `struct nxp_nci_info`.
- Dependencies: firmware API, NCI core, completions, mutexes.
- Integration role: ties `core.c`, `firmware.c`, and transport drivers together.
- Risks: protocol framing/endian expectations live in macros rather than typed fields, so misuse is easy outside the small call graph. `fw_info` stores raw pointers into firmware data and depends on serialized access by `info_lock` plus workqueue execution.
- Study notes: `max_payload` is transport-provided and directly shapes firmware chunk sizes.

## `sources/bpf-next/drivers/nfc/pn533/Kconfig`
- Purpose: build configuration for the PN533 core and its USB/I2C/UART transports.
- Important symbols/config: base `CONFIG_NFC_PN533`, plus `CONFIG_NFC_PN533_USB`, `CONFIG_NFC_PN533_I2C`, and `CONFIG_NFC_PN532_UART`.
- Dependencies: USB/I2C/SERIAL_DEV_BUS as appropriate.
- Integration role: selects the shared core when a transport is enabled.
- Risks: none in runtime logic.
- Study notes: PN532 UART is treated as a transport-specific module under the PN533 core umbrella.

## `sources/bpf-next/drivers/nfc/pn533/Makefile`
- Purpose: object layout for PN533 transport modules and the shared core.
- Important symbols/config: `pn533_usb-objs`, `pn533_i2c-objs`, `pn532_uart-objs`, and `obj-$(CONFIG_...)` rules.
- Dependencies: matching Kconfig symbols.
- Integration role: builds `pn533.o` plus one transport object per enabled bus.
- Risks: none beyond standard build wiring.
- Study notes: transport modules are extremely thin because most logic lives in `pn533.c`.

## `sources/bpf-next/drivers/nfc/pn533/i2c.c`
- Purpose: I2C transport/PHY for PN532/PN533 devices using the shared PN533 core.
- Important symbols: `pn533_i2c_send_ack()`, `pn533_i2c_send_frame()`, `pn533_i2c_abort_cmd()`, `pn533_i2c_read()`, IRQ handler `pn533_i2c_irq_thread_fn()`, and `i2c_phy_ops`.
- Dependencies: I2C, interrupt handling, `pn53x_common_init()`, `pn533_finalize_setup()`, and NFC registration helpers.
- Integration role: implements the PN533 PHY contract, retries TX after `-EREMOTEIO`, reads a fixed upper-bound frame including the READY byte, and hands parsed frames to `pn533_recv_frame()`.
- Risks: RX always reads the maximum possible frame size in one transaction and only later trims using `rx_frame_size()`, so it assumes the device presents that much data. `hard_fault` is latched after remote I/O failure and future operations short-circuit.
- Study notes: the I2C IRQ is falling-edge, shared, and oneshot. This transport is instantiated specifically as `PN533_DEVICE_PN532` with no Type B protocols.

## `sources/bpf-next/drivers/nfc/pn533/pn533.c`
- Purpose: the main PN533/PN532 core implementing command framing, command queueing, polling, target activation, DEP, initiator/target data exchange, and common device setup.
- Important symbols: frame helpers (`pn533_std_*`, `pn533_rx_frame_is_ack()`), async command machinery (`__pn533_send_async()`, `pn533_wq_cmd*`), polling/target parsers (`pn533_target_found_*`, `pn533_start_poll()`), DEP handlers, fragmentation/reassembly helpers, and registration helpers (`pn53x_common_init()`, `pn53x_register_nfc()`).
- Dependencies: NFC core, workqueues/timers/SKB queues, transport `pn533_phy_ops`, optional custom `pn533_frame_ops`, and per-transport registration wrappers.
- Integration role: central state machine for all PN533 transports. Transports only send/receive raw frames; this file handles higher-level command sequencing, response matching, poll/listen loops, and target-mode data flow.
- Risks: this is heavily stateful and asynchronous, with a single global `dev->cmd` and multiple work items coordinating via queues and timers. Error cleanup around fragmented exchanges is subtle. Unsolicited or malformed frames are reduced to command-completion errors, so transport recovery is mostly “fail current command and continue”.
- Study notes: device-type branches matter. PN532 autopoll, Pasori-specific reset/config, ACR122 framing differences, DEP active/passive setup, and target-mode MI chaining all live here rather than in transport files.

## `sources/bpf-next/drivers/nfc/pn533/pn533.h`
- Purpose: shared API, constants, framing structs, device state, and transport/frame op contracts for the PN533 stack.
- Important symbols/config: device-type IDs, protocol masks, command codes, return-code masks, frame structs (`pn533_std_frame`, `pn533_ext_frame`), `struct pn533`, `struct pn533_cmd`, `struct pn533_frame_ops`, `struct pn533_phy_ops`.
- Dependencies: NFC types and transport implementations.
- Integration role: common header consumed by all PN533 source files.
- Risks: many invariants are encoded as macros and packed-layout assumptions; transports must supply exactly compatible framing/headroom/tailroom behavior. `struct pn533` mixes command, poll, target, and transport state, so lifetime/locking bugs tend to be cross-cutting.
- Study notes: the core can swap `frame_ops` to support nonstandard wrappers like ACR122 without rewriting command logic.

## `sources/bpf-next/drivers/nfc/pn533/uart.c`
- Purpose: serdev UART transport for PN532 devices, with wakeup sequencing and stream reassembly.
- Important symbols: `struct pn532_uart_phy`, `enum send_wakeup`, `pn532_uart_send_frame()`, `pn532_uart_abort_cmd()`, timeout handler `pn532_cmd_timeout()`, frame detector `pn532_uart_rx_is_frame()`, and serdev receive callback `pn532_receive_buf()`.
- Dependencies: serdev, timer API, the shared PN533 core, and the PN532 autopoll device type.
- Integration role: writes wakeup bytes before commands when needed, scans the byte stream for complete PN532 frames, retries the current output buffer on timeout, and registers the NFC device through `pn53x_register_nfc()`.
- Risks: timeout resend uses `cur_out_buf` directly, so correctness depends on the command buffer still being valid. The stream parser only detects plausible frame boundaries, leaving full validity to the core; noisy lines can therefore cause repeated resync/false starts. Overflow just trims `recv_skb`, silently discarding accumulated bytes.
- Study notes: probe opens the serial port to run setup at 115200 baud, then closes it again; later `dev_up`/`dev_down` handle runtime open/close and wakeup policy.

## `sources/bpf-next/drivers/nfc/pn533/usb.c`
- Purpose: USB transport for PN533-family devices, including special ACR122 handling.
- Important symbols: `struct pn533_usb_phy`, in/out/ack URBs, `pn533_usb_send_frame()`, ACK/response handlers, `pn533_usb_abort_cmd()`, and ACR122-specific frame ops/CCID helpers.
- Dependencies: USB bulk URBs, PN533 core helpers, and optional alternative frame ops for ACR122.
- Integration role: sends one request at a time, then arms the IN URB for either ACK+response or direct response depending on transport protocol type. Probe selects device type/protocols from USB IDs, optionally powers on ACR122 readers, runs common setup, and registers NFC.
- Risks: ownership and teardown of URBs/buffers are manual and spread across several error paths. ACR122 deviates from the normal PN533 framing model, so `frame_ops` correctness is critical. Abort on ACR122 intentionally does nothing because the device reacts badly to standard cancel flow.
- Study notes: `pn533_out_complete()` converts bulk-write completion into a synchronous wait primitive, so TX is serialized at the USB-transport layer before the shared PN533 command queue even considers responses.

## `sources/bpf-next/drivers/nfc/pn544/Kconfig`
- Purpose: build configuration for the PN544 HCI core and its I2C/MEI transports.
- Important symbols/config: base `CONFIG_NFC_PN544` selects `CRC_CCITT`; `CONFIG_NFC_PN544_I2C` depends on `NFC_HCI`, `I2C`, `NFC_SHDLC`; `CONFIG_NFC_PN544_MEI` depends on `NFC_HCI` and `NFC_MEI_PHY`.
- Dependencies: HCI stack plus transport-specific prerequisites.
- Integration role: controls whether the HCI core and each bus binding are built.
- Risks: none at runtime, but the core assumes HCI/LLC layers unavailable in the NCI-based drivers above.
- Study notes: unlike PN533/NXP-NCI, PN544 is an HCI stack with explicit firmware-download support in the I2C path.

## `sources/bpf-next/drivers/nfc/pn544/Makefile`
- Purpose: object layout for the PN544 HCI core and its transports.
- Important symbols/config: `pn544_i2c-objs`, `pn544_mei-objs`, and `obj-$(CONFIG_...)` rules.
- Dependencies: Kconfig selections.
- Integration role: composes the shared `pn544.o` core plus I2C/MEI wrappers.
- Risks: none beyond build wiring.
- Study notes: the shared core is transport-agnostic; firmware download is only contributed by `i2c.o`.

## `sources/bpf-next/drivers/nfc/pn544/i2c.c`
- Purpose: PN544 I2C PHY with both normal HCI-over-SHDLC framing and a vendor firmware-download mode.
- Important symbols: HCI framing constants (`PN544_HCI_I2C_LLC_*`), GPIO names, firmware frame/secure blob structs, `pn544_hci_i2c_platform_init()`, framed read/write helpers, firmware state machine `pn544_hci_i2c_fw_work()`, and the I2C IRQ handler.
- Dependencies: I2C, CRC-CCITT, GPIO descriptors, HCI/LLC core, firmware API, and `pn544_hci_probe()`.
- Integration role: detects EN polarity heuristically, toggles EN/FW GPIOs for HCI vs FW mode, adds/removes len+CRC around SHDLC frames, and implements the transport-specific firmware writer/checker used by the PN544 core callback.
- Risks: firmware blob parsing is largely trust-based and branches by hardware variant (`C2` vs `C3`), so malformed images can corrupt control flow. The resynchronization logic on bad CRC/length is complicated but essential; future edits need to preserve the “flush unread bus data” behavior. EN-polarity autodetection is heuristic and may mis-detect on unusual hardware.
- Study notes: firmware download has three wait states (`WAIT_WRITE_ANSWER`, `WAIT_CHECK_ANSWER`, `WAIT_SECURE_WRITE_ANSWER`) and reports via `nfc_fw_download_done()` once the work item exits.

## `sources/bpf-next/drivers/nfc/pn544/mei.c`
- Purpose: minimal MEI transport binding for the PN544 HCI core.
- Important symbols: `pn544_mei_probe()`, `pn544_mei_remove()`, `pn544_mei_tbl`, and `module_mei_cl_driver`.
- Dependencies: Intel MEI NFC PHY helper (`../mei_phy.h`) and the shared PN544 HCI core.
- Integration role: allocates an `nfc_mei_phy`, probes the PN544 core with `LLC_NOP_NAME` and MEI framing sizes, and tears everything down on remove.
- Risks: no firmware-download callback is provided here, so MEI-backed devices cannot use the I2C firmware path. Error handling is simple and fully dependent on `nfc_mei_phy_alloc()` / `pn544_hci_probe()`.
- Study notes: this file is essentially adapter glue; nearly all behavior lives in `pn544.c` and the MEI PHY helper outside this subset.

## `sources/bpf-next/drivers/nfc/pn544/pn544.c`
- Purpose: core PN544 HCI driver implementing startup configuration, polling, target discovery, DEP, raw tag transceive helpers, target-mode send/receive, secure-element management, and firmware-download delegation.
- Important symbols: proprietary gates/registers/events, `pn544_gates`, state enum `pn544_state`, `pn544_hci_ready()`, `pn544_hci_start_poll()`, `pn544_hci_im_transceive()`, `pn544_hci_event_received()`, `pn544_hci_probe()/remove()`.
- Dependencies: NFC HCI core, transport `nfc_phy_ops`, optional firmware-download callback, and vendor-specific gate/register semantics.
- Integration role: allocates/registers `nfc_hci_dev`, loads a large vendor register-init table on ready, maps HCI gates to target protocols, bridges transport TX through `xmit`, and exposes SE discovery/enable/disable.
- Risks: `pn544_hci_ready()` hardcodes a long opaque hardware init sequence with minimal abstraction; regressions there would be difficult to diagnose. Raw transceive handling rewrites payloads for MIFARE auth and FeliCa, so protocol-specific bugs can surface far from transport code. Event handling assumes exact proprietary payload shapes and mostly treats deviations as protocol errors.
- Study notes: this is distinctly HCI-driven, not NCI-driven. Firmware download is only a callback dispatch to the I2C transport using `hdev->sw_romlib` to select hardware variant behavior.

## `sources/bpf-next/drivers/nfc/pn544/pn544.h`
- Purpose: tiny shared header for the PN544 HCI core and transports.
- Important symbols/config: `DRIVER_DESC`, mode constants `PN544_HCI_MODE` / `PN544_FW_MODE`, `fw_download_t`, and `pn544_hci_probe()/remove()`.
- Dependencies: NFC HCI types.
- Integration role: defines the transport-to-core probe contract and the optional firmware-download callback signature.
- Risks: the firmware callback is loosely typed (`void *context`, `u8 hw_variant`), so correctness depends on each transport/core pair agreeing on context layout and variant meaning.
- Study notes: all PN544 transport files include this header; nearly all substantive behavior is elsewhere.
