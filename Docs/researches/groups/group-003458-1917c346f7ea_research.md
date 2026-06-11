## `sources/bpf-next/drivers/usb/serial/whiteheat.c`
- Purpose: USB-serial driver for Connect Tech WhiteHEAT devices, including a pre-renumeration firmware loader path and the normal 4-port serial device path.
- Important symbols: `whiteheat_fake_device` handles the fake VID/PID and calls `ezusb_fx1_ihex_firmware_download()` for `whiteheat_loader.fw` then `whiteheat.fw`; `whiteheat_device` is the real `usb_serial_driver`; `COMMAND_PORT` is port 4 and is reserved for firmware command/control traffic.
- State and control flow: `whiteheat_command_private` serializes command-port URB use with a `mutex`, completion flag, waitqueue, and a small `result_buffer`; per-data-port state is only `whiteheat_private.mcr`.
- Integration role: `whiteheat_open()` starts the command port, sends firmware open/purge/setup commands, clears halts, then delegates data I/O to `usb_serial_generic_open()`; close is symmetric and reports TX completion before shutting down.
- Dependencies: usb-serial core callbacks, EZ-USB firmware downloader, termios helpers, `whiteheat.h` command/struct ABI, and bulk URB callbacks for command completion.
- Risks: `mcr` is explicitly noted as lacking locking; `firm_setup_port()` ignores the return value of `firm_send_command()`; `stop_command_port()` decrements `port_running` unconditionally, so mismatched open/close paths would underflow logical state; command replies other than a few known opcodes are only debug-logged.
- Study notes: the command plane is separate from the data plane; firmware replies are asynchronous and re-arm the command read URB in `command_port_read_callback()`, while normal TTY traffic stays on generic usb-serial paths.

## `sources/bpf-next/drivers/usb/serial/whiteheat.h`
- Purpose: firmware/protocol ABI for WhiteHEAT command messages and replies.
- Important symbols: command opcodes `WHITEHEAT_OPEN`..`WHITEHEAT_CMD_FAILURE`, flow/parity constants, and packed `struct whiteheat_port_settings`, which encodes port number, little-endian baud, framing, software/hardware flow control, and loopback.
- Integration role: `whiteheat.c` builds these structs and sends them verbatim over the command endpoint; correctness of field order and packing matters for device firmware compatibility.
- Dependencies: Linux integer types (`__u8`, `__le32`, `__u16`) and consumer code in `whiteheat.c`.
- Risks: ABI is firmware-facing, so any layout change would break protocol; only `whiteheat_port_settings` is explicitly packed, so consumers must use the other structs exactly as defined by current compiler/kernel ABI expectations.
- Study notes: the file also documents device semantics the C file relies on, such as `WHITEHEAT_GET_DTR_RTS` returning `mcr`, status/event bit meanings, EEPROM layout in `whiteheat_hw_info`, and NAND-like “dump/test” command families that this driver mostly does not use.

## `sources/bpf-next/drivers/usb/serial/wishbone-serial.c`
- Purpose: tiny usb-serial driver for a Wishbone-Serial adapter that needs vendor-specific open/close signaling in addition to generic serial I/O.
- Important symbols: `usb_gsi_openclose()` sends vendor control request `0xB0` with `wValue` 1 or 0 to mark stream start/end; `wishbone_serial_open()` and `_close()` wrap generic open/close.
- Dependencies: usb-serial core, USB control messaging, interface-number lookup via `cur_altsetting->desc.bInterfaceNumber`.
- Integration role: ensures the Etherbone/Wishbone side renegotiates bus parameters at stream start and drops cycle state at stream end before/after ordinary bulk serial traffic.
- Risks: only open/close are specialized; there is no extra recovery if the device loses sync mid-stream; close ignores errors from `usb_gsi_openclose(port, 0)`.
- Study notes: the ID table matches a vendor-specific interface triple (`0xFF/0xFF/0xFF`), so binding is intentionally narrow.

## `sources/bpf-next/drivers/usb/serial/xr_serial.c`
- Purpose: multi-device USB-to-serial driver for several MaxLinear/Exar families with different vendor register maps and capabilities.
- Important symbols: `struct xr_type` abstracts per-chip register width, USB recipient, register addresses, optional hooks, and feature bits; `xr_types[]` defines four hardware families; `struct xr_data` stores selected type, channel, and RS-485 config.
- Core mechanics: `xr_set_reg()`/`xr_get_reg()` issue vendor control transfers using chip-specific encoding; line setup is split between XR21V141X custom register programming (`xr21v141x_set_line_settings()`, fractional baud masks) and CDC `SET_LINE_CODING` for other families.
- Integration role: `xr_probe()` claims the CDC data interface and stores type info; `xr_port_probe()` enables “custom driver” mode when needed, initializes GPIO direction/mode, and derives the channel number from interface numbering.
- User-facing features: modem control via active-low GPIO bits, break control, hardware/software flow control, DTR/RTS management, and `TIOCGRS485`/`TIOCSRS485` with sanitization of supported flags.
- Dependencies: usb-serial core, CDC descriptor parsing, USB class requests, `serial_rs485`, termios helpers, and family-specific GPIO/UART register semantics.
- Risks: some helper calls intentionally ignore failures (`xr_set_flow_mode()` writes several registers without checking every return); `xr_tiocmset_port()` overwrites `ret` on the second register write; unsupported CS5/CS6 modes are silently rewritten to prior/default width.
- Study notes: this file is a good example of a table-driven driver: most family differences are captured in `xr_type`, while the higher-level tty logic stays shared.

## `sources/bpf-next/drivers/usb/serial/xsens_mt.c`
- Purpose: minimal binding driver for Xsens motion tracker USB interfaces that should appear as a single serial port only on interface 1.
- Important symbols: `xsens_mt_probe()` accepts only `bInterfaceNumber == 1`; the driver otherwise just publishes a one-port `usb_serial_driver`.
- Dependencies: usb-serial core and static VID/PID matching for several MTi models.
- Integration role: effectively acts as a filter so the usb-serial subsystem binds only to the intended interface of composite Xsens devices.
- Risks: there is no device-specific open/configuration logic, so all behavior depends on generic usb-serial handling and interface numbering staying stable across firmware variants.
- Study notes: simple probe gating is the entire specialization here.

## `sources/bpf-next/drivers/usb/storage/Kconfig`
- Purpose: Kconfig surface for the USB mass-storage stack, its debug mode, protocol variants, and many per-device subdrivers.
- Important configuration: `USB_STORAGE` is the main tristate and depends on `SCSI`; `USB_UAS` depends on both `SCSI` and `USB_STORAGE`; per-device options like `USB_STORAGE_ALAUDA`, `USB_STORAGE_DATAFAB`, and `USB_STORAGE_ENE_UB6250` build separate `ums-*` modules.
- Integration role: gates which subdrivers get compiled and whether `debug.c`’s verbose logging is enabled via `CONFIG_USB_STORAGE_DEBUG`.
- Dependencies: SCSI stack broadly, `PM` for `REALTEK_AUTOPM`, and `INPUT` for `USB_STORAGE_ONETOUCH`.
- Risks: several help texts imply device-specific fallback behavior if disabled; enabling only a vendor module without the generic stack is impossible because all are nested under `if USB_STORAGE`.
- Study notes: this file is the authoritative build-time map for the files under `drivers/usb/storage/`.

## `sources/bpf-next/drivers/usb/storage/Makefile`
- Purpose: object composition for the USB storage subsystem and vendor-specific `ums-*` modules.
- Important configuration: `ccflags-y := -I $(srctree)/drivers/scsi` and `-DDEFAULT_SYMBOL_NAMESPACE='"USB_STORAGE"'`; `usb-storage.o` is composed from `scsiglue.o protocol.o transport.o usb.o initializers.o sierra_ms.o option_ms.o usual-tables.o` plus optional `debug.o`.
- Integration role: ties Kconfig symbols to final modules, e.g. `obj-$(CONFIG_USB_STORAGE_ALAUDA) += ums-alauda.o` with `ums-alauda-y := alauda.o`.
- Dependencies: all vendor submodules import the `USB_STORAGE` symbol namespace exposed by the core build.
- Risks: missing a file in a `*-y` list would silently omit functionality from that module; the namespace define means exported symbols are expected to be consumed under `"USB_STORAGE"`.
- Study notes: useful for locating which files form the generic core versus which are standalone vendor transports.

## `sources/bpf-next/drivers/usb/storage/alauda.c`
- Purpose: SCSI-to-vendor-protocol bridge for Alauda-based SmartMedia/xD card readers, including media detection, logical-to-physical block mapping, ECC handling, and block remapping.
- Important symbols: `struct alauda_media_info` tracks card geometry plus `lba_to_pba`/`pba_to_lba` maps; `struct alauda_info` stores per-port media state and sense data; `alauda_card_ids[]` provides geometry lookup from media signature byte; ECC tables are built by `nand_init_ecc()`.
- Core mechanics: `alauda_transport()` emulates a subset of SCSI (`INQUIRY`, `TEST_UNIT_READY`, `READ_CAPACITY`, `READ_10`, `WRITE_10`, `REQUEST_SENSE`, `ALLOW_MEDIUM_REMOVAL`); media changes are detected by `alauda_check_media()`, which can reinitialize capacity/maps and report `UNIT_ATTENTION`.
- Mapping logic: `alauda_read_map()` scans redundancy data for every physical block in a zone, validates parity/address fields, and populates translation tables; writes allocate a fresh unused PBA, patch block metadata/ECC, write the new block, then erase the old one.
- Dependencies: usb-storage core helpers (`usb_stor_probe1/2`, bulk/control transfer helpers, `fill_inquiry_response`, xfer-buf helpers), SCSI opcodes, and unusual-device tables from `unusual_alauda.h`.
- Risks: heavy reliance on reverse-engineered metadata semantics; many failures collapse to generic transport errors; several warnings use `printk()` and continue, which may mask partial corruption; `alauda_ensure_map_for_zone()` ignores the return value of `alauda_read_map()`.
- Study notes: this file contains a complete flash translation layer for older removable media rather than a thin transport shim.

## `sources/bpf-next/drivers/usb/storage/cypress_atacb.c`
- Purpose: extends transparent SCSI transport with ATA PASS-THROUGH emulation over Cypress ATACB vendor commands on supported USB/ATA bridges.
- Important symbols: `cypress_atacb_passthrough()` intercepts `ATA_12` and `ATA_16`, rewrites them into a vendor-specific 16-byte command (`0x24/0x24` header), and optionally synthesizes ATA Return Descriptor sense data when `CK_COND` is requested.
- Integration role: `cypress_probe()` selects either ATACB-enhanced or plain transparent SCSI mode depending on descriptor string-index heuristics that identify older CY7C68300 A-revision hardware.
- Dependencies: usb-storage transparent protocol helper, SCSI error helpers, ATA constants from `linux/ata.h`, and unusual-device tables from `unusual_cypress.h`.
- Risks: only limited ATA protocols are accepted (`no data`, `PIO in`, `PIO out`); LBA48 is rejected despite ATA_16 support if upper bytes are nonzero; command rewriting mutates `srb->cmnd` in place and must carefully restore it on every path.
- Study notes: the sense-building path reads ATA taskfile registers by issuing a second vendor command and repackaging the result into descriptor-format sense.

## `sources/bpf-next/drivers/usb/storage/datafab.c`
- Purpose: vendor transport for Datafab USB-to-ATA CompactFlash readers, translating a small SCSI subset into ATA-like bulk commands.
- Important symbols: `struct datafab_info` stores detected sector count/size and selected LUN; `datafab_determine_lun()` probes dual-slot devices by issuing IDENTIFY DEVICE to candidate LUNs; `datafab_transport()` handles `INQUIRY`, `READ/WRITE_{10,12}`, `READ_CAPACITY`, `TEST_UNIT_READY`, `REQUEST_SENSE`, `MODE_SENSE_{6,10}`, `START_STOP`, and medium removal.
- Core mechanics: `datafab_read_data()` and `_write_data()` chunk transfers to at most 64 KiB, build 8-byte ATA-ish command blocks into `us->iobuf`, and shuttle payload through bounce buffers plus `usb_stor_access_xfer_buf()`.
- Dependencies: usb-storage bulk helpers, SCSI command decoding, unusual-device tables from `unusual_datafab.h`.
- Integration role: registered as `us->transport` in `datafab_probe()`, with bulk-only reset and `max_lun = 1`.
- Risks: SCSI emulation is intentionally “bogus” in places; mode-sense data is hard-coded; media-change detection depends on `START_STOP` behavior observed experimentally; some response checks are minimal, e.g. write completion only validates a two-byte status pair.
- Study notes: unlike `alauda.c`, this driver is mostly a thin ATA command shim with some dual-slot discovery logic, not a full flash mapping layer.

## `sources/bpf-next/drivers/usb/storage/debug.c`
- Purpose: debug/logging implementation for the USB storage core.
- Important symbols: `usb_stor_show_command()` maps many SCSI opcodes to human-readable names and dumps up to 16 command bytes; `usb_stor_show_sense()` formats sense key plus ASC/ASCQ using SCSI helper tables; `usb_stor_dbg()` emits `dev_vprintk_emit(LOGLEVEL_DEBUG, ...)` against the USB device.
- Dependencies: `struct us_data`, SCSI debug/string helpers, and `debug.h` declarations/macros.
- Integration role: exported `usb_stor_dbg()` is used by both core and vendor `ums-*` modules; other helpers are only compiled when `CONFIG_USB_STORAGE_DEBUG` is enabled.
- Risks: command-name table is partial and defaults to “unknown command”; debug output volume can be high for verbose transports.
- Study notes: this file is only built when `USB_STORAGE_DEBUG` is enabled in the Makefile.

## `sources/bpf-next/drivers/usb/storage/debug.h`
- Purpose: debug API surface with compile-time elision when verbose storage debugging is disabled.
- Important symbols: under `CONFIG_USB_STORAGE_DEBUG`, declares `usb_stor_show_command()`, `usb_stor_show_sense()`, `usb_stor_dbg()`, and `US_DEBUG(x)` passthrough; otherwise `usb_stor_dbg()` becomes a dead-code inline macro wrapper and `US_DEBUG(x)` disappears.
- Integration role: lets transport code keep debug callsites without runtime overhead in non-debug builds.
- Dependencies: `struct us_data` and `struct scsi_cmnd` are referenced through declarations included by consumers.
- Risks: non-debug builds still type-check `usb_stor_dbg()` arguments only via the dead inline path; debug-only side effects inside `US_DEBUG(...)` vanish entirely.
- Study notes: this pattern is standard kernel conditional logging, but here it also controls whether `debug.c` is linked at all.

## `sources/bpf-next/drivers/usb/storage/ene_ub6250.c`
- Purpose: large vendor driver for ENE UB6250 readers supporting SD and MemoryStick, with firmware blob loading and a substantial in-driver MemoryStick translation layer.
- Important symbols: firmware names `ene-ub6250/*.bin`; `struct ene_ub6250_info` tracks per-media status, SD geometry, MemoryStick control state, bounce buffer, last loaded firmware pattern, and synthesized SCSI status; `ene_load_bincode()` swaps device microcode based on operation mode.
- Core mechanics: `ene_send_scsi_cmd()` manually drives BOT CBW/data/CSW exchanges; SCSI front-ends `sd_scsi_irp()` and `ms_scsi_irp()` emulate a narrow command set; `ene_transport()` initializes card state and dispatches to SD or MS handlers depending on readiness bits.
- SD path: `ene_sd_init()` loads two init firmware stages, captures SD/MMC capacity fields from returned registers, and `sd_scsi_read/write()` use firmware mode `SD_RW_PATTERN` with vendor CDBs `0xF1`/`0xF0`.
- MemoryStick path: much larger, with boot-block parsing (`ms_lib_process_bootblock()`), logical/physical map allocation, bad block tracking, extra-area parsing, copy-on-write block replacement, and separate handling for MSPro versus classic MS.
- Dependencies: usb-storage core transport/probe helpers, Linux firmware loader, many custom on-media structs/macros, and unusual-device tables from `unusual_ene_ub6250.h`.
- Risks: this file is complex and error-prone; there are visible inconsistencies such as repeated macro definitions, mixed return-code domains, pervasive unchecked helper returns, probable logic bug in `ene_transport()` (`!(SD_Ready) || (MS_Ready)`), and many `printk`/`pr_info` debug traces left in hot paths.
- Study notes: this is effectively two drivers plus on-device firmware management in one file; understanding it requires separating BOT transport mechanics, SD microcode protocol, and classic MemoryStick flash management.

## `sources/bpf-next/drivers/usb/storage/freecom.c`
- Purpose: transport driver for Freecom USB/IDE adapters that tunnel ATAPI commands and data through fixed-size vendor packet formats.
- Important symbols: packet structs `freecom_cb_wrap`, `freecom_xfer_wrap`, `freecom_status`; packet-type constants like `FCM_PACKET_ATAPI`, `FCM_PACKET_STATUS`, `FCM_PACKET_INPUT`, `FCM_PACKET_OUTPUT`.
- Core mechanics: `freecom_transport()` sends a 64-byte ATAPI packet, polls status packets until not busy, derives transfer length from adapter status for some commands, then uses `freecom_readdata()` or `freecom_writedata()` to move payload and fetch final status.
- Initialization/reset: `init_freecom()` sends vendor control messages (`0x4c` to read an init string, `0x4d` reset magic values) with sleeps between reset phases; `usb_stor_freecom_reset()` is effectively unimplemented and returns `FAILED`.
- Dependencies: usb-storage bulk/control helpers, SCSI command buffer, unusual-device tables from `unusual_freecom.h`.
- Risks: protocol correctness depends on undocumented vendor packet semantics; timeouts are handled by repeated status commands rather than robust recovery; write-path comments still note missing validation (“!!IMPLEMENT!!”) around drive readiness before sending data.
- Study notes: this is a transport adapter, not a SCSI emulation layer; it expects real ATAPI/SCSI commands from upper layers and only repackages them.

## `sources/bpf-next/drivers/usb/storage/initializers.c`
- Purpose: device-specific one-shot initialization hooks used by the generic usb-storage core for known quirky devices.
- Important symbols: `usb_stor_euscsi_init()` sends a vendor control message to enable multi-target mode; `usb_stor_ucr61s2b_init()` crafts a BOT CBW with the literal `"\xec\x0a\x06\x00$PCCHIPS"` to enable all four slots; `usb_stor_huawei_e220_init()` sends a standard `SET_FEATURE` request to switch Huawei E220 into multi-port mode.
- Dependencies: usb-storage control/bulk helpers, CBW/CSW structs from `transport.h`, and debug logging.
- Integration role: these functions are referenced through unusual-device metadata and run during probe/init in the core, not as standalone drivers.
- Risks: they assume exact device behavior and generally ignore detailed response semantics; failures are mostly reduced to `0` or `-EIO` without richer diagnosis.
- Study notes: this file is the “quirk activation” counterpart to the unusual device tables included by vendor modules and the core.

## `sources/bpf-next/drivers/usb/storage/initializers.h`
- Purpose: declarations for the special usb-storage initializer hooks.
- Important symbols: prototypes for `usb_stor_euscsi_init()`, `usb_stor_ucr61s2b_init()`, and `usb_stor_huawei_e220_init()`.
- Integration role: shared interface between unusual-device metadata/core probe logic and the initializer implementations in `initializers.c`.
- Dependencies: includes `usb.h` and `transport.h` for `struct us_data` and related transport definitions.
- Risks: none in isolation; correctness depends entirely on the corresponding implementation functions being kept in sync with how the core invokes them.
- Study notes: small file, but it marks which initializer hooks are part of the visible usb-storage internal API here.
