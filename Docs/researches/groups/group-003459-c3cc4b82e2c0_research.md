## `sources/bpf-next/drivers/usb/storage/isd200.c`
- Purpose: USB mass-storage subdriver for the ISD200 ASIC, which bridges USB to ATA/ATAPI through a vendor ATA Command Block (`union ata_cdb`) rather than native ATA transport.
- Important symbols/config: `isd200_info` holds cached ATA identify data, synthetic inquiry data, register buffers, and an embedded `scsi_cmnd`; `isd200_action()` builds device-specific ATA CDBs for status read, reset, enum, soft reset, and identify; `isd200_scsi_to_ata()` translates a small SCSI subset (`INQUIRY`, `READ/WRITE_10`, `READ_CAPACITY`, media commands) into ATA register writes.
- Dependencies/integration: plugs into usb-storage via `isd200_probe()`, sets `us->proto_handler = isd200_ata_command`, and can dynamically switch ATAPI devices to `usb_stor_transparent_scsi_command`; relies on usb-storage bulk/control helpers, ATA ID helpers, and SCSI buffer helpers from `protocol.c`.
- Risks/study notes: heavy use of magic register bits and timing (`msleep`, jiffies-based enum loops); synthetic sense generation is lossy and maps ATA errors somewhat oddly; embedded fake `scsi_cmnd`/`scsi_device` setup is fragile and tightly coupled to kernel internals; ATAPI detection path frees `us->extra` mid-initialization, so lifecycle assumptions matter.

## `sources/bpf-next/drivers/usb/storage/jumpshot.c`
- Purpose: transport driver for the Lexar Jumpshot CompactFlash reader, speaking a small ATA-like control/bulk protocol and faking enough SCSI behavior for block I/O.
- Important symbols/config: `jumpshot_info` caches sector count, sector size, and sense triplet; `jumpshot_read_data()` / `jumpshot_write_data()` chunk transfers through a bounce buffer capped at 64 KiB; `jumpshot_handle_mode_sense()` synthesizes a few mode pages and sense failures for unsupported page requests.
- Dependencies/integration: overrides `us->transport` in `jumpshot_probe()`, uses usb-storage buffer walkers (`usb_stor_access_xfer_buf`) and generic inquiry filling, and lazily allocates `us->extra` on first command.
- Risks/study notes: `jumpshot_write_data()` initializes `waitcount` but never increments it, so a bad-status polling loop can spin indefinitely; READ CAPACITY depends on raw IDENTIFY reply bytes rather than structured ATA helpers; inquiry and mode-sense responses are mostly synthetic, so behavior is compatibility-driven rather than standards-complete.

## `sources/bpf-next/drivers/usb/storage/karma.c`
- Purpose: small quirk transport for the Rio Karma player, which must be switched into and out of storage mode with a vendor bulk handshake.
- Important symbols/config: `rio_karma_send_command()` emits a 40-byte `"RIOP\0"` command with a rolling static sequence number and waits for a 512-byte ack; `karma_data` tracks `in_storage` and a receive buffer; command constants are `RIO_ENTER_STORAGE`, `RIO_LEAVE_STORAGE`, and `RIO_RESET`.
- Dependencies/integration: `rio_karma_init()` allocates driver state and enters storage mode during device init; `rio_karma_transport()` wraps normal `usb_stor_Bulk_transport()` and only intercepts `READ_10` and `START_STOP`.
- Risks/study notes: protocol state is minimal and assumes `READ_10` is the first access needing storage mode; static `seq` is shared at file scope rather than per device; failures return transport-level failure without richer recovery logic.

## `sources/bpf-next/drivers/usb/storage/onetouch.c`
- Purpose: adds an input-device side channel for Maxtor OneTouch button events on top of the normal usb-storage function.
- Important symbols/config: `usb_onetouch` owns the interrupt URB, coherent DMA buffer, and `input_dev`; `usb_onetouch_irq()` reports `KEY_PROG1` when bit `0x02` is present in the 2-byte interrupt packet; `onetouch_connect_input()` assumes endpoint 2 of a 3-endpoint interface is the interrupt-in endpoint.
- Dependencies/integration: uses usb-storage probe flow unchanged for storage, but stores `usb_onetouch` in `us->extra`, installs `extra_destructor`, and under `CONFIG_PM` registers `suspend_resume_hook` to stop/restart the URB.
- Risks/study notes: endpoint layout is hard-coded and device-specific; error handling depends on input/USB core ownership rules; this file is mostly orthogonal to storage transport and is useful to study as an example of a composite “extra function” layered onto `us_data`.

## `sources/bpf-next/drivers/usb/storage/option_ms.c`
- Purpose: ZeroCD mode-switch helper for Option mobile broadband devices that initially enumerate as mass storage.
- Important symbols/config: module param `option_zero_cd` selects `ZCD_FORCE_MODEM` or `ZCD_ALLOW_MS`; `option_inquiry()` sends a handcrafted BOT CBW-like inquiry and validates vendor strings `"Option"` / `"ZCOPTION"`; `option_rezero()` sends a fixed vendor message to switch modes.
- Dependencies/integration: intended as an init hook from the unusual-device table; uses only usb-storage bulk helpers and returns `-EIO` after a successful mode switch so the storage interface tears down and the modem personality can re-enumerate.
- Risks/study notes: command blocks and expected replies are hard-coded magic bytes; reply/CSW contents are mostly ignored beyond vendor detection; this is a policy shim, not a storage transport.

## `sources/bpf-next/drivers/usb/storage/option_ms.h`
- Purpose: tiny header exporting `option_ms_init(struct us_data *us)` for unusual-device init wiring.
- Important symbols/config: include guard `_OPTION_MS_H_`; single extern declaration only.
- Dependencies/integration: depends on `struct us_data` from the usb-storage core headers.
- Risks/study notes: no local logic; useful only as the ABI boundary for the mode-switch helper.

## `sources/bpf-next/drivers/usb/storage/protocol.c`
- Purpose: common protocol helpers for usb-storage, covering command shaping (`pad12`, `ufi`, transparent SCSI) and transfer-buffer access across scatterlists.
- Important symbols/config: `usb_stor_pad12_command()` and `usb_stor_ufi_command()` normalize command size to 12 bytes; UFI path also fixes transfer lengths for `INQUIRY`, `MODE_SENSE_10`, and `REQUEST_SENSE`; `usb_stor_access_xfer_buf()` is the core SG walker used by many quirk drivers.
- Dependencies/integration: all helpers dispatch through `usb_stor_invoke_transport()` from the transport layer; SG access relies on `sg_mapping_iter`, `scsi_sglist()`, and `scsi_set_resid()`.
- Risks/study notes: callers rely on `usb_stor_access_xfer_buf()` to maintain `sgptr`/`offset` incrementally across chunked copies; correctness depends on `srb->cmd_len` and SCSI buffer metadata already being sane.

## `sources/bpf-next/drivers/usb/storage/protocol.h`
- Purpose: public header for protocol entry points and transfer-buffer helpers.
- Important symbols/config: declares protocol handlers and `enum xfer_buf_dir { TO_XFER_BUF, FROM_XFER_BUF }`; exposes `usb_stor_access_xfer_buf()` and `usb_stor_set_xfer_buf()`.
- Dependencies/integration: shared by quirk transports that need to synthesize inquiry/sense/capacity data or bounce data through SG lists.
- Risks/study notes: this is a narrow API surface, but many device-specific drivers depend on it for data marshaling correctness.

## `sources/bpf-next/drivers/usb/storage/realtek_cr.c`
- Purpose: Realtek RTS51xx card-reader driver with custom BOT wrappers, vendor memory/status commands, auto-delink configuration, and optional runtime-PM/autosuspend behavior.
- Important symbols/config: `rts51x_chip` holds per-reader status blocks, flags, power state, and a backup of the original protocol handler; `rts51x_bulk_transport()` / `_special()` build BOT CBW/CSW traffic manually; many helpers read/write internal registers (`0xFE47`, `0xFE77`, etc.) to configure auto-delink and oscillator behavior; `CONFIG_REALTEK_AUTOPM` adds state machine `RTS51X_STAT_*` and timer-driven suspend logic.
- Dependencies/integration: init hook `init_realtek_cr()` allocates chip state, derives max LUN with class control request, probes per-LUN status, then may replace `us->proto_handler` with `rts51x_invoke_transport()` to intercept selected SCSI commands around autosuspend; custom probe also supplies its own USB suspend/resume callbacks.
- Risks/study notes: dense device-ID/firmware-specific magic with many register writes and duplicated status parsing; stateful autosuspend path alters normal SCSI semantics for `TEST_UNIT_READY` and `ALLOW_MEDIUM_REMOVAL`; visible code includes suspicious register/address mixups in power-down autodelink handling; static locals like `card_first_show` are shared across devices.

## `sources/bpf-next/drivers/usb/storage/scsiglue.c`
- Purpose: usb-storage’s main SCSI-host glue layer, bridging `us_data` to the SCSI midlayer, device quirks, queueing, error handling, `/proc/scsi`, and sysfs.
- Important symbols/config: `usb_stor_host_template` defines queueing, EH handlers, DMA alignment, default `max_sectors`, and sysfs group; `sdev_configure()` applies many transport/media quirks (`fix_capacity`, mode-sense preferences, VPD suppression, `no_write_same`, etc.); `queuecommand_lck()` enqueues one active command into `us->srb`.
- Dependencies/integration: depends on transport/protocol layers for actual execution and reset; exports `usb_stor_host_template_init()` and `usb_stor_sense_invalidCDB` for subdrivers and quirk handlers.
- Risks/study notes: this file centralizes many policy decisions keyed off `us->fflags`, so behavior can change materially without touching device-specific code; only one command per device is queued at once; abort/reset logic is tightly synchronized around `us->dflags`, host lock, and `us->notify`.

## `sources/bpf-next/drivers/usb/storage/scsiglue.h`
- Purpose: header for the SCSI glue exports used across usb-storage subdrivers.
- Important symbols/config: declarations for `usb_stor_report_device_reset()`, `usb_stor_report_bus_reset()`, `usb_stor_host_template_init()`, and exported sense template `usb_stor_sense_invalidCDB`.
- Dependencies/integration: lets protocol/transport quirks reuse standard reset reporting and host-template setup.
- Risks/study notes: no logic here; it defines the small public contract between subdrivers and the shared SCSI glue.

## `sources/bpf-next/drivers/usb/storage/sddr09.c`
- Purpose: SmartMedia driver for SanDisk SDDR-09 / Shuttle EUSB-01 devices, including media geometry discovery, NAND ECC handling, logical-to-physical block mapping, and vendor command translation.
- Important symbols/config: large NAND support layer (`nand_flash_ids`, ECC tables, `nand_compute_ecc()`); `sddr09_card_info` stores capacity, page/block geometry, and LBA↔PBA maps; vendor commands are wrapped by `sddr09_read20/21/22`, `sddr09_writeX`, `sddr09_erase`, `sddr09_read_status`, and `sddr09_read_deviceID`; `sddr09_transport()` fakes inquiry/mode-sense/sense and translates `READ/WRITE_10`.
- Dependencies/integration: initialization path `sddr09_common_init()` resets configuration, allocates card info, and initializes ECC tables; probe supports both plain SDDR-09 and `USB_PR_DPCM_USB` combo-reader mode via `dpcm_transport()`.
- Risks/study notes: many media-format assumptions are embedded directly in mapping/ECC logic; fake-sense state (`sensekey`, `sensecode`, `havefakesense`) and ECC tables are file-scope statics, not per-device; write path rewrites whole physical blocks and repairs ECC opportunistically, so it is correctness-critical and hard to audit.

## `sources/bpf-next/drivers/usb/storage/sddr55.c`
- Purpose: SmartMedia driver for SanDisk SDDR-55, with its own bulk-only vendor command set, media map parsing, and block remap handling for writes.
- Important symbols/config: `sddr55_card_info` tracks geometry, read-only/fatal state, per-device sense buffer, last access time, and LBA↔PBA maps; `sddr55_status()`, `sddr55_get_capacity()`, and `sddr55_read_map()` derive current card state; `sddr55_read_data()` / `sddr55_write_data()` operate through bounce buffers one logical block at a time.
- Dependencies/integration: `sddr55_transport()` synthesizes `INQUIRY`, `MODE_SENSE_10`, `REQUEST_SENSE`, and handles `READ/WRITE_10` using map lookups; probe installs this as a fully custom transport with a no-op reset callback.
- Risks/study notes: mapping logic enforces a 250/256 logical-to-physical usage pattern and can force the card read-only on inconsistencies; `sddr55_reset()` does nothing, so recovery is limited; status polling and sense-setting are simple and device-specific rather than standards-rich.

## `sources/bpf-next/drivers/usb/storage/shuttle_usbat.c`
- Purpose: driver for SCM/Shuttle USB-ATAPI bridge devices, covering both HP8200e ATAPI CD-RW units and USBAT-based flash readers through one vendor-command engine.
- Important symbols/config: extensive register/command definitions for USBAT control space; `usbat_info` stores detected device type plus flash capacity/sense state; core helpers issue vendor register reads/writes, user-I/O toggles, conditional block transfers, and ATA status polling; `init_usbat()` performs a long hardware bring-up sequence and then chooses `usbat_hp8200e_transport` or `usbat_flash_transport`.
- Dependencies/integration: set up as a usb-storage transport override in probe; flash path emulates SCSI over ATA sector commands and media-change sensing, while HP8200 path wraps packet commands into ATA PACKET sequences and uses `usbat_hp8200e_rw_block_test()` for large I/O.
- Risks/study notes: very timing-sensitive, with many sleeps, status polls, and undocumented magic constants; global static `transferred` is shared across devices and commands; init and transport behavior depend heavily on side effects in bridge registers, making this one of the more fragile quirk drivers in the set.

## `sources/bpf-next/drivers/usb/storage/sierra_ms.c`
- Purpose: Sierra Wireless TRU-Install mode-management helper, deciding whether a composite device should stay in mass-storage mode or switch to modem mode.
- Important symbols/config: module param `swi_tru_install` supports normal logic, force-MS, or force-modem; `struct swoc_info` models the vendor response from `SWIMS_USB_REQUEST_GetSwocInfo`; `containsFullLinuxPackage()` gates whether Linux software exists on the virtual CD.
- Dependencies/integration: init hook `sierra_ms_init()` uses raw USB control messages, not storage transport, and returns `-EIO` after mode switching so enumeration restarts; it also publishes a read-only `truinst` sysfs attribute on the USB interface.
- Risks/study notes: logic is policy-driven and SKU-range based rather than generic; retry behavior is fixed at three attempts with `schedule_timeout_uninterruptible`; the sysfs attribute exposes live vendor info but cleanup/removal is not shown in this file.
