## `sources/bpf-next/drivers/nfc/port100.c`
Purpose: USB driver for Sony Port-100 NFC readers, bridging the Linux `nfc_digital` stack to the device’s proprietary framed command protocol.

Important symbols/configuration: protocol/capability masks (`PORT100_PROTOCOLS`, `PORT100_CAPABILITIES`), frame layout helpers (`port100_frame`, checksum macros, ACK frame), RF/framing tables (`in_rf_settings`, `tg_rf_settings`, `in_protocols`, `tg_protocols`), and the driver state structs `port100` and `port100_cmd`.

Dependencies/integration: depends on USB bulk URBs and `net/nfc/digital.h`; probe negotiates command type, reads firmware version, allocates/registers `nfc_digital_dev`, and exposes initiator/target ops through `port100_digital_ops`.

Risks/study notes: command state is effectively single-flight via `dev->cmd`; cancellation is subtle (`cmd_cancel`, `out_urb_lock`, ACK-as-cancel). Array indexing is guarded but protocol correctness relies on exact framing/checksum rules and careful SKB head/tailroom management. Response parsing assumes minimum payload sizes in several paths.

## `sources/bpf-next/drivers/nfc/s3fwrn5/Kconfig`
Purpose: Kconfig entry points for Samsung S3FWRN5 core and transport drivers.

Important symbols/configuration: `NFC_S3FWRN5` is transport-agnostic core, `NFC_S3FWRN5_I2C` depends on `NFC_NCI && I2C`, `NFC_S3FWRN82_UART` depends on `NFC_NCI && SERIAL_DEV_BUS`; core selects `CRYPTO_LIB_SHA1` for firmware hashing.

Dependencies/integration: transport configs `select NFC_S3FWRN5`, so core logic is shared by I2C and UART frontends.

Risks/study notes: no default for UART, explicit `default n` only on I2C. Build coverage depends on matching bus stack and NCI core enablement.

## `sources/bpf-next/drivers/nfc/s3fwrn5/Makefile`
Purpose: Builds Samsung S3FWRN5 core and its I2C/UART transport modules.

Important symbols/configuration: core object aggregation `s3fwrn5-objs = core.o firmware.o nci.o phy_common.o`; transport modules are thin wrappers (`i2c.o`, `uart.o`).

Dependencies/integration: `CONFIG_NFC_S3FWRN5` yields shared core object; transport configs build separate modules that link against that shared code.

Risks/study notes: clean separation makes transport-specific debugging easier; changes in shared headers affect all three modules.

## `sources/bpf-next/drivers/nfc/s3fwrn5/core.c`
Purpose: Main NCI-facing driver logic for Samsung S3FWRN5, including mode transitions, firmware update entry, and NCI device registration.

Important symbols/configuration: protocol mask `S3FWRN5_NFC_PROTOCOLS`; firmware helpers `s3fwrn5_firmware_init/update`; NCI lifecycle ops `s3fwrn5_nci_open/close/send/post_setup`; exported entry points `s3fwrn5_probe`, `s3fwrn5_remove`, `s3fwrn5_recv_frame`.

Dependencies/integration: depends on abstract PHY ops from `s3fwrn5.h`, firmware support from `firmware.c`, proprietary NCI RF config from `nci.c`, and the generic NCI core (`nci_allocate_device`, `nci_core_reset/init`).

Risks/study notes: mode handling is central: only `S3FWRN5_MODE_NCI` permits normal transmit, firmware update temporarily switches to `MODE_FW`, then forces a reset/init. `post_setup` silently skips bootloader flow if firmware file is unavailable.

## `sources/bpf-next/drivers/nfc/s3fwrn5/firmware.c`
Purpose: Implements the bootloader protocol for Samsung firmware download and image parsing.

Important symbols/configuration: message prep/send helpers (`s3fwrn5_fw_prep_msg`, `s3fwrn5_fw_send_msg`), update steps (`_get_bootinfo`, `_enter_update_mode`, `_update_sector`, `_complete_update_mode`), image parser `s3fwrn5_fw_request_firmware`, version comparison, and SHA-1 digesting before download.

Dependencies/integration: uses firmware blobs from userspace (`request_firmware`), SHA-1 from `crypto/sha1.h`, completion-based reply matching, and transport writes via `s3fwrn5_write`.

Risks/study notes: firmware header offsets are trusted after only a minimum-size check; there is no visible bounds validation for embedded offsets/sizes. `s3fwrn5_fw_get_base_addr` hardcodes supported hardware versions, so unsupported revisions fail update setup.

## `sources/bpf-next/drivers/nfc/s3fwrn5/firmware.h`
Purpose: Declares firmware protocol constants, packet layouts, parsed firmware image metadata, and firmware API surface.

Important symbols/configuration: wire structs like `s3fwrn5_fw_header`, bootinfo/update command payloads, `s3fwrn5_fw_image`, and mutable session state in `s3fwrn5_fw_info`.

Dependencies/integration: included by both the core driver and firmware implementation; also ties into `struct nci_dev` and firmware-name sizing via `NFC_FIRMWARE_NAME_MAXSIZE`.

Risks/study notes: structures are not explicitly `__packed`; layout assumptions rely on UAPI-sized integer fields. `parity` and `rsp` are per-session state and must be serialized by caller logic.

## `sources/bpf-next/drivers/nfc/s3fwrn5/i2c.c`
Purpose: I2C PHY for S3FWRN5, handling GPIO/clock setup, transport reads/writes, IRQ-driven receive, and hookup to the shared core.

Important symbols/configuration: `struct s3fwrn5_i2c_phy`, bus ops in `i2c_phy_ops`, retry-on-`-EREMOTEIO` write path, mode-sensitive receive parsing in `s3fwrn5_i2c_read`, and GPIO names `"en"`/`"wake"`.

Dependencies/integration: depends on `phy_common` helpers for power/mode/wake, `s3fwrn5_probe/remove` for NCI registration, optional input clock via `devm_clk_get_optional_enabled`, and threaded IRQ delivery.

Risks/study notes: header parsing switches between NCI and firmware header sizes based on current mode; a stale mode can mis-parse input length. IRQ handler ignores read return codes beyond invoking read, so transport errors are not escalated aggressively.

## `sources/bpf-next/drivers/nfc/s3fwrn5/nci.c`
Purpose: Proprietary NCI extension layer for Samsung RF register configuration.

Important symbols/configuration: proprietary opcode table `s3fwrn5_nci_prop_ops`; RF register download function `s3fwrn5_nci_rf_configure`; fixed transfer chunk size `S3FWRN5_RFREG_SECTION_SIZE`.

Dependencies/integration: uses `nci_prop_cmd` against the core NCI device, firmware blobs for RF config, and command structs from `nci.h`.

Risks/study notes: checksum is a raw 32-bit additive sum over 4-byte words and assumes firmware size is compatible with that stepping. `*((u32 *)(fw->data+i))` is alignment-sensitive C but tolerated in kernel style on supported architectures.

## `sources/bpf-next/drivers/nfc/s3fwrn5/nci.h`
Purpose: Declares Samsung proprietary NCI opcodes, payload/response layouts, and RF configuration API.

Important symbols/configuration: opcodes `NCI_PROP_SET_RFREG`, `START_RFREG`, `STOP_RFREG`, `FW_CFG`; command payloads like `nci_prop_set_rfreg_cmd` and `nci_prop_fw_cfg_cmd`.

Dependencies/integration: included by `core.c` and `nci.c`; exposes the property-op table to the main NCI registration path.

Risks/study notes: payload structs are simple fixed-field wrappers; no explicit packing annotations, so callers rely on natural layout.

## `sources/bpf-next/drivers/nfc/s3fwrn5/phy_common.c`
Purpose: Shared GPIO-based power, wake, and mode-transition helpers for S3FWRN5 PHYs.

Important symbols/configuration: `s3fwrn5_phy_set_wake`, `s3fwrn5_phy_power_ctrl`, `s3fwrn5_phy_set_mode`, `s3fwrn5_phy_get_mode`; boot timing constant `S3FWRN5_EN_WAIT_TIME`.

Dependencies/integration: used by both I2C and UART transports; operates on the common GPIO/mutex container from `phy_common.h`.

Risks/study notes: `s3fwrn5_phy_power_ctrl` mutates `mode` before all GPIO sequencing completes; callers assume no failure path from GPIO toggling. Wake asserts incur an unconditional sleep.

## `sources/bpf-next/drivers/nfc/s3fwrn5/phy_common.h`
Purpose: Shared transport-side state and helper prototypes for S3FWRN5 physical layers.

Important symbols/configuration: `struct phy_common` holds `nci_dev`, GPIOs, a mutex, and current mode; exposes wake/mode/power helpers.

Dependencies/integration: central header for I2C and UART PHY implementations and shared mode semantics.

Risks/study notes: transport code depends on this mutex for both power-state and RX/TX ordering, so misuse can introduce subtle mode races.

## `sources/bpf-next/drivers/nfc/s3fwrn5/s3fwrn5.h`
Purpose: Top-level shared header for Samsung S3FWRN5 core and PHY abstraction.

Important symbols/configuration: mode enum `S3FWRN5_MODE_*`, `s3fwrn5_phy_ops` callback table, `s3fwrn5_info` core state, and inline wrappers `s3fwrn5_set_mode/get_mode/set_wake/write`.

Dependencies/integration: ties together core, firmware, and transport code; core logic never talks directly to I2C/UART, only through `phy_ops`.

Risks/study notes: inline wrappers return `-EOPNOTSUPP` if a PHY callback is absent; callers mostly assume mandatory ops exist.

## `sources/bpf-next/drivers/nfc/s3fwrn5/uart.c`
Purpose: UART/serdev PHY for S3FWRN82, using the same S3FWRN5 core with a simpler byte-stream receiver.

Important symbols/configuration: `struct s3fwrn82_uart_phy`, `serdev_device_write` transmit path, fixed baudrate `115200`, receive framing based on 3-byte NCI header and payload length byte at offset 2.

Dependencies/integration: plugs into the shared PHY ops and `s3fwrn5_probe/remove`; uses serdev client ops for RX callbacks.

Risks/study notes: RX logic is NCI-only and does not understand firmware-mode framing, so this transport appears suited to S3FWRN82 operational mode rather than firmware download. Partial frame accumulation lives in a single `recv_skb` with fixed size 258.

## `sources/bpf-next/drivers/nfc/st-nci/Kconfig`
Purpose: Kconfig definitions for STMicroelectronics ST-NCI core and I2C/SPI transports.

Important symbols/configuration: `NFC_ST_NCI` core tristate, `NFC_ST_NCI_I2C` gated by `NFC_NCI && I2C`, `NFC_ST_NCI_SPI` gated by `NFC_NCI && SPI`.

Dependencies/integration: transport modules `select NFC_ST_NCI`, making the shared NCI/NDLC core available beneath both frontends.

Risks/study notes: no extra crypto or helper selects here; platform support hinges on generic NCI plus bus support.

## `sources/bpf-next/drivers/nfc/st-nci/Makefile`
Purpose: Builds the ST-NCI shared core and separate I2C/SPI transport modules.

Important symbols/configuration: core module aggregates `ndlc.o core.o se.o vendor_cmds.o`; bus modules are `st-nci_i2c.o` and `st-nci_spi.o`.

Dependencies/integration: transport objects are thin wrappers around the shared NDLC + NCI core.

Risks/study notes: secure-element and vendor-command logic are always part of the core build, not optional subfeatures.

## `sources/bpf-next/drivers/nfc/st-nci/core.c`
Purpose: Core NCI-facing driver for ST chips using the NDLC transport layer.

Important symbols/configuration: proprietary init command via `st_nci_init`, running-state flag `ST_NCI_RUNNING`, transport open/close/send ops, proprietary protocol mapper `st_nci_get_rfprotocol`, and registration path `st_nci_probe/remove`.

Dependencies/integration: depends on `ndlc_*` transport, secure-element helpers (`st_nci_discover_se`, etc.), and vendor command registration. Allocates `nci_dev` with proprietary op table.

Risks/study notes: open/close are mostly transport toggles; `send` returns `-EBUSY` if not marked running. `st_nci_probe` calls `st_nci_vendor_cmds_init` before NCI registration, so failure there aborts device bring-up.

## `sources/bpf-next/drivers/nfc/st-nci/i2c.c`
Purpose: I2C transport for ST-NCI chips, wrapping NDLC frames over a fixed-size I2C framing convention.

Important symbols/configuration: enable/disable toggles RESET GPIO and IRQ state; `st_nci_i2c_read` reads a 4-byte NDLC/NCI header then payload using the encoded big-endian length; max frame size 250 bytes.

Dependencies/integration: uses `ndlc_probe/remove`, `nfc_phy_ops`, ACPI GPIO mapping for `"reset-gpios"`, and device properties for `ese-present` / `uicc-present`.

Risks/study notes: the receive path treats short reads as fatal transport problems. Error handling in IRQ thread discards bad frames silently after returning `IRQ_HANDLED`, leaving recovery to higher-level NDLC timers or reopen logic.

## `sources/bpf-next/drivers/nfc/st-nci/ndlc.c`
Purpose: Implements ST’s NDLC low-level reliable link layer: PCB framing, ACK/NACK/WAIT handling, retransmission queues, and watchdog timers.

Important symbols/configuration: timers `T1`, `T1_WAIT`, `T2`; PCB bit definitions; queues `send_q`, `ack_pending_q`, `rcv_q`; work-driven state machine `llt_ndlc_sm_work`.

Dependencies/integration: sits between bus PHYs and the NCI core. `ndlc_send` prepends PCB, PHY `write` transmits raw frames, and received data frames are forwarded to `nci_recv_frame`.

Risks/study notes: retransmission logic rewrites PCB bits in queued SKBs. `T2` expiry closes the link and sets `hard_fault = -EREMOTEIO`. Cleanup purges `rcv_q` and `send_q` but not `ack_pending_q`, which merits attention when studying teardown behavior.

## `sources/bpf-next/drivers/nfc/st-nci/ndlc.h`
Purpose: Public NDLC state definition and API for ST-NCI transport frontends and core.

Important symbols/configuration: `struct llt_ndlc` encapsulates timers, queues, `hard_fault`, `powered`, device pointer, and `nfc_phy_ops`.

Dependencies/integration: consumed by `core.c`, `i2c.c`, and `spi.c`; `st-nci.h` includes it to tie the overall driver together.

Risks/study notes: `hard_fault` is transport-global mutable state used as a sticky error latch across layers.

## `sources/bpf-next/drivers/nfc/st-nci/se.c`
Purpose: Secure-element and HCI-network management for ST-NCI devices, including pipe discovery, NFCEE enable/disable, APDU routing, ATR parsing, and transaction/connectivity events.

Important symbols/configuration: gate/host/pipe constants, `st_nci_gates`, BWI/timeout calculation, `st_nci_hci_load_session`, SE control path `st_nci_control_se`, APDU callback flow in `st_nci_se_io`, and timeout recovery via soft/hard reset events.

Dependencies/integration: heavily uses NCI HCI helpers (`nci_hci_*`), NFCEE mode control, NFC SE notification APIs, and timers/completions in `st_nci_se_info`.

Risks/study notes: many paths depend on asynchronous HCI hot-plug and pipe-open events completing within timers. Transaction event parsing is careful but still trusts tags/lengths after basic checks. APDU timeout recovery alternates soft reset then hard reset across failures.

## `sources/bpf-next/drivers/nfc/st-nci/spi.c`
Purpose: SPI transport for ST-NCI chips using the same NDLC framing as I2C.

Important symbols/configuration: `st_nci_spi_write` uses full-duplex `spi_sync_transfer`, capturing simultaneous RX data; `st_nci_spi_read` mirrors the I2C framing model with 4-byte header plus payload.

Dependencies/integration: plugs into `ndlc_probe/remove`, uses RESET GPIO, ACPI/OF matching, and propagates SE presence flags.

Risks/study notes: write-side synchronous RX can inject received data back into NDLC during transmit, so ordering is more complex than I2C. Invalid length sets `hard_fault = 1`, not a standard negative errno.

## `sources/bpf-next/drivers/nfc/st-nci/st-nci.h`
Purpose: Shared declarations for the ST-NCI driver family: flags, proprietary constants, secure-element state, and exported cross-file APIs.

Important symbols/configuration: flags `ST_NCI_RUNNING` and `ST_NCI_FACTORY_MODE`, proprietary gate/command IDs, `st_nci_se_info`, vendor subcommand enum, and `st_nci_info` holding `ndlc` plus SE state.

Dependencies/integration: central contract for core, SE, vendor-command, and transport files.

Risks/study notes: many cross-module interactions mutate `st_nci_info->flags` and nested timer/completion state; studying call ordering matters more than raw data structures here.

## `sources/bpf-next/drivers/nfc/st-nci/vendor_cmds.c`
Purpose: Exposes ST-specific maintenance and factory operations as NFC vendor commands over generic netlink.

Important symbols/configuration: vendor subcommand handlers for factory mode, HCI/NCI management data get/set, firmware update start/end, direct load, loopback, VDC measurement/comparison, and manufacturer-specific info.

Dependencies/integration: uses `nci_set_vendor_cmds`, generic netlink reply helpers (`nfc_vendor_cmd_alloc_reply_skb`, `nfc_vendor_cmd_reply`), and HCI/NCI command helpers.

Risks/study notes: firmware update flow toggles `dev->fw_download_in_progress`; `HCI_DM_DIRECT_LOAD` refuses unless a prior start succeeded. Several commands blindly return raw device payloads to userspace.

## `sources/bpf-next/drivers/nfc/st21nfca/Kconfig`
Purpose: Kconfig for the ST21NFCA HCI-based core and its I2C transport.

Important symbols/configuration: `NFC_ST21NFCA` selects `CRC_CCITT`; `NFC_ST21NFCA_I2C` depends on `NFC_HCI && I2C && NFC_SHDLC`.

Dependencies/integration: transport selects the shared core; CRC dependency matches the custom byte-stuffed I2C framing in the transport layer.

Risks/study notes: only I2C transport is visible in this subset; build requires the older HCI stack plus SHDLC.

## `sources/bpf-next/drivers/nfc/st21nfca/Makefile`
Purpose: Builds the ST21NFCA HCI core and its I2C transport module.

Important symbols/configuration: core object set `core.o dep.o se.o vendor_cmds.o`; transport module `st21nfca_i2c.o`.

Dependencies/integration: separates PHY framing from HCI/DEP/SE logic.

Risks/study notes: no additional transport variants here; all advanced behavior lives in the core objects.

## `sources/bpf-next/drivers/nfc/st21nfca/core.c`
Purpose: Main HCI driver for ST21NFCA, including session restoration, polling configuration, target discovery, transceive dispatch, DEP setup, and secure-element hookups.

Important symbols/configuration: proprietary gates/constants, persistent gate map `st21nfca_gates`, open/close/ready ops, start/stop poll logic, target parsers for ISO14443A/F and ISO15693, and HCI op table `st21nfca_hci_ops`.

Dependencies/integration: built atop `nfc_hci`, uses DEP helpers from `dep.c`, SE helpers from `se.c`, vendor hooks from `vendor_cmds.c`, and transport callbacks via `nfc_phy_ops`.

Risks/study notes: polling code uses gate constants as bitmasks when comparing with protocol masks, which is non-obvious and worth verifying against caller conventions. Session recovery reconstructs pipe mappings dynamically rather than clearing them.

## `sources/bpf-next/drivers/nfc/st21nfca/dep.c`
Purpose: Implements NFC-DEP peer-to-peer logic for ST21NFCA in both target and initiator roles.

Important symbols/configuration: ATR/PSL/DEP packet structs, PFB bit helpers, target-mode handlers (`st21nfca_tm_*`), initiator-mode send/receive paths (`st21nfca_im_send_atr_req`, `st21nfca_im_send_dep_req`), and deferred TX work.

Dependencies/integration: plugs into HCI event and transceive callbacks from `core.c`, uses generic NFC DEP helpers (`nfc_dep_link_is_up`, `nfc_tm_data_received`, `nfc_tm_activated`).

Risks/study notes: packet parsing is manual and length-sensitive. Timeout/PNI handling is stateful in `dep_info`; malformed or unexpected PDUs mostly log and continue rather than forcing link reset.

## `sources/bpf-next/drivers/nfc/st21nfca/i2c.c`
Purpose: I2C transport for ST21NFCA using a custom byte-stuffed, CRC-protected HCI LLC framing.

Important symbols/configuration: SOF/EOF byte `0x7e`, escape byte `0x7d`, frame head/tailroom, reboot command in `st21nfca_hci_platform_init`, CRC helpers, repacking logic that removes byte stuffing and validates CRC, and multi-stage read lengths `len_seq`.

Dependencies/integration: depends on `crc_ccitt`, `nfc_hci_recv_frame`, SHDLC LLC naming, and the HCI core probe path `st21nfca_hci_probe`.

Risks/study notes: receive logic is the most intricate part of this subset. It reconstructs frames across multiple IRQ-driven reads without an explicit size field and retries CRC failures because RF/SWP activity can corrupt I2C transfers. `pending_skb` lifecycle and `hard_fault` propagation are central to failure analysis.

## `sources/bpf-next/drivers/nfc/st21nfca/se.c`
Purpose: Secure-element control, APDU routing, timeout recovery, and connectivity/transaction event handling for ST21NFCA.

Important symbols/configuration: activation/deactivation events, ATR/BWI parsing, `st21nfca_hci_control_se`, `st21nfca_hci_se_io`, timeout work `st21nfca_se_wt_work`, and event handlers for connectivity and APDU reader gates.

Dependencies/integration: uses HCI events/params, NFC SE APIs, timers, completions, and workqueues; attached via the HCI ops table in `core.c`.

Risks/study notes: APDU timeouts schedule work that alternates soft and hard reset recovery. Activation waits on hot-plug plus host-list queries, so failures can be timing-dependent.

## `sources/bpf-next/drivers/nfc/st21nfca/st21nfca.h`
Purpose: Shared declarations for the ST21NFCA HCI driver family.

Important symbols/configuration: framing size constants for the custom LLC, gate IDs, vendor OUI, SE/DEP/vendor state structs, driver state enum, and all exported helper prototypes.

Dependencies/integration: included across core, transport, DEP, SE, and vendor-command files; defines the in-memory contract for `st21nfca_hci_info`.

Risks/study notes: many asynchronous subsystems share a single `st21nfca_hci_info` object, so the header is useful for understanding ownership of callbacks, timers, and pending SKBs.

## `sources/bpf-next/drivers/nfc/st21nfca/vendor_cmds.c`
Purpose: ST21NFCA vendor-command surface for factory/maintenance operations and loopback.

Important symbols/configuration: handlers for factory mode, HCI management data get/set, firmware/data load/reset, field generator, generic HCI param fetch, and loopback event round-trip via `vendor_info.req_completion`.

Dependencies/integration: registered through `nfc_hci_set_vendor_cmds`; uses HCI send/get helpers and netlink reply SKBs.

Risks/study notes: loopback waits on an event callback to populate `rx_skb`; reset restarts the LLC explicitly after sending the reset command asynchronously. Factory mode is stored in `hdev->quirks`.

## `sources/bpf-next/drivers/nfc/st95hf/Kconfig`
Purpose: Kconfig for the ST95HF SPI-based NFC digital transceiver driver.

Important symbols/configuration: single option `NFC_ST95HF`, depending on `SPI && NFC_DIGITAL`.

Dependencies/integration: indicates this driver uses the `nfc_digital` stack rather than HCI/NCI.

Risks/study notes: selects no helper libraries here; all implementation detail is in `spi.o` and `core.o`, which are not shown.

## `sources/bpf-next/drivers/nfc/st95hf/Makefile`
Purpose: Build rule for the ST95HF driver.

Important symbols/configuration: module `st95hf.o` is composed of `spi.o` and `core.o`.

Dependencies/integration: confirms a split between SPI transport and shared driver core.

Risks/study notes: with only build metadata visible, study of behavior must come from unseen `spi.c`/`core.c`; no further inference is justified.
