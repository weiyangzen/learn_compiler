## `sources/bpf-next/drivers/usb/storage/sierra_ms.h`
- Purpose: tiny header exposing the Sierra Wireless mass-storage initializer hook used by usb-storage unusual-device entries.
- Important symbol: `sierra_ms_init(struct us_data *us)`.
- Dependencies: relies on `struct us_data` being visible from includers; no local includes, so it is a pure forward API declaration.
- Integration role: referenced from the unusual device table in `unusual_devs.h` and included by `usb.c`.
- Risk/study note: behavior is entirely elsewhere; this file only establishes the ABI between the core driver and the Sierra-specific init routine.

## `sources/bpf-next/drivers/usb/storage/transport.c`
- Purpose: core USB mass-storage transport engine for control, bulk, interrupt, scatter-gather, auto-sense, reset, and protocol-specific CB/CBI/Bulk-Only command execution.
- Important symbols: `usb_stor_msg_common()`, `interpret_urb_result()`, `usb_stor_invoke_transport()`, `usb_stor_CB_transport()`, `usb_stor_Bulk_transport()`, `usb_stor_stop_transport()`, reset helpers, and `last_sector_hacks()`.
- Dependencies: tightly coupled to `struct us_data` state in `usb.h`, SCSI helpers from `scsiglue.h`/`scsi_*`, protocol constants from `transport.h`/`protocol.h`, and USB core URB / SG APIs.
- Integration role: this is the execution path selected by `usb.c` via `us->transport` and `us->transport_reset`; exported helpers are shared across usb-storage subdrivers.
- Risks: concurrency is subtle and central. `US_FLIDX_ABORTING`, `URB_ACTIVE`, `SG_ACTIVE`, `TIMED_OUT`, and disconnect/reset bits coordinate abort-safe URB lifecycle; mistakes here can deadlock kernel I/O or double-unlink URBs.
- Risks: Bulk-Only handling is quirk-heavy: learned CSW signature, optional tag ignore, fake sense on babble, skipped-data-phase detection, residue heuristics, slow-device delays, and device-specific stall clearing all affect correctness.
- Risks: `usb_stor_invoke_transport()` mixes transport result handling, auto-sense retries, SAT capability detection, READ(10) retry quirks, underflow enforcement, and reset escalation; it is the main place where SCSI-visible outcomes are synthesized.
- Study notes: `last_sector_hacks()` is a focused compatibility shim for devices overstating capacity; auto-sense logic explicitly downgrades from large to 18-byte sense when “sane sense” support proves unreliable.

## `sources/bpf-next/drivers/usb/storage/transport.h`
- Purpose: public header for usb-storage transport-layer return codes and exported transport/reset APIs.
- Important configuration/constants: `USB_STOR_XFER_*` severity-ordered transfer results, `USB_STOR_TRANSPORT_*` command results, and `US_CBI_ADSC`.
- Dependencies: includes `linux/blkdev.h`; expects `struct us_data` and `struct scsi_cmnd` from transitive includes.
- Integration role: consumed by `usb.c`, transport implementations, and any subdriver needing the common transfer helpers.
- Risk/study note: the explicit distinction between transfer result and transport result drives later error recovery; mixing them would mis-handle auto-sense and reset escalation.

## `sources/bpf-next/drivers/usb/storage/uas-detect.h`
- Purpose: inline helper logic deciding whether a mass-storage interface should bind to UAS instead of usb-storage.
- Important symbols: `uas_is_interface()`, `uas_find_uas_alt_setting()`, `uas_find_endpoints()`, `uas_use_uas_driver()`.
- Dependencies: USB descriptors, HCD capabilities, `usb_stor_adjust_quirks()`, and usb-storage quirk flags from `usb.h`.
- Integration role: included by both `usb.c` and `uas.c`; `usb.c` uses it to decline binding when UAS is viable, while `uas.c` uses it during probe.
- Risks: endpoint discovery depends on `USB_DT_PIPE_USAGE` descriptors; malformed descriptors silently disable UAS fallback.
- Risks: ASMedia, Seagate, Realtek/HIKSEMI, controller SG, and streams checks are heuristic and heavily quirk-driven; the file encodes policy, not just detection.
- Study notes: UAS is rejected if scatter-gather is unsupported or if SuperSpeed streams are unavailable, even when descriptors advertise UAS.

## `sources/bpf-next/drivers/usb/storage/uas.c`
- Purpose: full USB Attached SCSI driver, separate from usb-storage, with native command queueing, streams support, and altsetting-based UAS binding.
- Important symbols: `struct uas_dev_info`, `struct uas_cmd_info`, command-state bitmask enum, `uas_submit_urbs()`, completion handlers, queuecommand/error handlers, reset/suspend/disconnect lifecycle, and `uas_driver`.
- Dependencies: USB/UAS headers, SCSI midlayer, `uas-detect.h`, `scsiglue.h`, and quirk flags shared with usb-storage.
- Integration role: registers its own `usb_driver`, claims UAS or bulk/SCSI interfaces when appropriate, allocates a `Scsi_Host`, maps four UAS endpoints, and manages command tags/streams directly.
- Risks: correctness depends on `cmdinfo->state` transitions across command, sense, and data URBs; completion ordering is intentionally flexible and guarded by `uas_try_complete()`.
- Risks: error handling does not send true device abort task management; `uas_eh_abort_handler()` only detaches local references and kills URBs, then reports failure.
- Risks: workqueue ownership matters. The dedicated reclaim-safe workqueue exists specifically to avoid deadlocks during EH/PM; reusing a generic queue would violate those assumptions.
- Study notes: non-streams operation delays data URB submission until READ_READY/WRITE_READY; streams mode submits data URBs up front. Queue depth is either 32 on non-SuperSpeed or returned by `usb_alloc_streams()`.
- Study notes: probe path switches interface altsetting to UAS, configures endpoints, reserves two tags (`qdepth - 2` usable), and schedules asynchronous host scan.

## `sources/bpf-next/drivers/usb/storage/unusual_alauda.h`
- Purpose: conditional unusual-device list for Alauda-based readers.
- Important entries: Fujifilm `0x0584:0x0008` and Olympus `0x07b4:0x010a`, both using `USB_PR_ALAUDA` and `init_alauda`.
- Dependencies: only active when `CONFIG_USB_STORAGE_ALAUDA{,_MODULE}` is enabled; relies on includer-defined `UNUSUAL_DEV`.
- Integration role: pulled into tables elsewhere to identify devices for the dedicated Alauda subdriver.
- Risk/study note: pure data table; ordering and revision ranges matter because matching is exact.

## `sources/bpf-next/drivers/usb/storage/unusual_cypress.h`
- Purpose: unusual-device table for Cypress ATA bridge variants with ATACB handling.
- Important entries: Cypress `6830`/`6831` plus a Super Top bridge, all forcing `USB_SC_CYP_ATACB`.
- Dependencies: gated by `CONFIG_USB_STORAGE_CYPRESS_ATACB{,_MODULE}` and the includer macro contract.
- Integration role: excludes these devices from generic usb-storage matching and feeds the proper subclass/protocol into generated tables.
- Risk/study note: these entries override device-reported behavior; wrong revision ranges would steer devices to the wrong transport path.

## `sources/bpf-next/drivers/usb/storage/unusual_datafab.h`
- Purpose: unusual-device table for Datafab CompactFlash / multi-card-reader hardware.
- Important entries: one primary reader plus multiple vendor-rebranded devices; one entry sets `US_FL_SINGLE_LUN`.
- Dependencies: enabled only with `CONFIG_USB_STORAGE_DATAFAB{,_MODULE}`.
- Integration role: lets the build generate ignore/match tables for a dedicated `USB_PR_DATAFAB` transport.
- Risk/study note: comments explicitly note uncertain support for some IDs, so this table is partly conservative compatibility policy rather than fully validated hardware coverage.

## `sources/bpf-next/drivers/usb/storage/unusual_devs.h`
- Purpose: master unusual-device database for usb-storage, including vendor/product/revision matching, override subclass/transport, init hooks, and quirk flags.
- Important content: macro-driven entries, `COMPLIANT_DEV` distinction for “works correctly” capacity entries, optional `NO_SDDR09` gating, inclusion of `unusual_uas.h`, and fallback `USUAL_DEV` protocol/transport tuples at the end.
- Dependencies: requires includer-defined `UNUSUAL_DEV`/`COMPLIANT_DEV`/`USUAL_DEV`; references many init routines and quirk bits defined elsewhere.
- Integration role: included by both `usb.c` and `usual-tables.c`, so a single source populates the runtime unusual-device metadata and the USB ID table.
- Risks: this is policy-heavy kernel ABI data. A single wrong flag can change inquiry emulation, locking, READ CAPACITY behavior, UAS suppression, write cache policy, or protocol selection.
- Study notes: comments are operationally valuable; many entries document why a flag exists, especially for `US_FL_IGNORE_RESIDUE`, `US_FL_FIX_CAPACITY`, `US_FL_NO_*`, `US_FL_GO_SLOW`, and init-function-based mode switching.

## `sources/bpf-next/drivers/usb/storage/unusual_ene_ub6250.h`
- Purpose: unusual-device table for ENE UB6250 readers.
- Important entry: `0x0cf2:0x6250`, generic `USB_SC_DEVICE` / `USB_PR_DEVICE`.
- Dependencies: gated by `CONFIG_USB_STORAGE_ENE_UB6250{,_MODULE}`.
- Integration role: marks the device for the dedicated subdriver path rather than the generic driver.
- Risk/study note: no quirks or init hook here; the primary role is device ownership selection.

## `sources/bpf-next/drivers/usb/storage/unusual_freecom.h`
- Purpose: unusual-device table for the Freecom USB-IDE adaptor.
- Important entry: `0x07ab:0xfc01`, subclass `USB_SC_QIC`, transport `USB_PR_FREECOM`, init hook `init_freecom`.
- Dependencies: enabled with `CONFIG_USB_STORAGE_FREECOM{,_MODULE}`.
- Integration role: steers this device into the Freecom-specific transport implementation.
- Risk/study note: subclass override is notable; this device is not meant to follow the generic reported protocol.

## `sources/bpf-next/drivers/usb/storage/unusual_isd200.h`
- Purpose: unusual-device table for In-System Design ISD200 ASIC-based bridges.
- Important entries: Sony, In-System, and ATI branded IDs, all using `USB_SC_ISD200`, `USB_PR_BULK`, and `isd200_Initialization`.
- Dependencies: gated by `CONFIG_USB_STORAGE_ISD200{,_MODULE}`.
- Integration role: ensures these bridges run their special initialization sequence before generic SCSI traffic.
- Risk/study note: repeated use of the init hook suggests the initializer is essential to functional bring-up, not an optional quirk.

## `sources/bpf-next/drivers/usb/storage/unusual_jumpshot.h`
- Purpose: unusual-device table for the Lexar Jumpshot CF reader.
- Important entry: `0x05dc:0x0001`, transport `USB_PR_JUMPSHOT`, with `US_FL_NEED_OVERRIDE`.
- Dependencies: gated by `CONFIG_USB_STORAGE_JUMPSHOT{,_MODULE}`.
- Integration role: overrides generic interpretation and routes to the Jumpshot-specific transport.
- Risk/study note: `US_FL_NEED_OVERRIDE` indicates the device’s descriptors are known-bad enough that warnings about “unneeded override” should not fire.

## `sources/bpf-next/drivers/usb/storage/unusual_karma.h`
- Purpose: unusual-device table for the Rio Karma.
- Important entry: `0x045a:0x5210`, transport `USB_PR_KARMA`, init hook `rio_karma_init`.
- Dependencies: gated by `CONFIG_USB_STORAGE_KARMA{,_MODULE}`.
- Integration role: dedicated matching and initialization for the Karma protocol/device mode.
- Risk/study note: pure identification data; actual behavior is elsewhere.

## `sources/bpf-next/drivers/usb/storage/unusual_onetouch.h`
- Purpose: unusual-device table for Maxtor OneTouch button support.
- Important entries: `0x0d49:0x7000` and `0x7010`, both using `onetouch_connect_input`.
- Dependencies: gated by `CONFIG_USB_STORAGE_ONETOUCH{,_MODULE}`.
- Integration role: attaches the Maxtor-specific input/button extension during device initialization.
- Risk/study note: this is an extension hook rather than transport override, so matching affects extra peripheral functionality in addition to storage.

## `sources/bpf-next/drivers/usb/storage/unusual_realtek.h`
- Purpose: unusual-device table for Realtek RTS51xx card readers.
- Important entries: several Realtek vendor/product IDs all using `init_realtek_cr`.
- Dependencies: gated by `CONFIG_USB_STORAGE_REALTEK{,_MODULE}`.
- Integration role: ensures Realtek card readers are captured by the special initializer path.
- Risk/study note: all entries share the same generic subclass/transport but differ only by ID, implying the init path is the important discriminator.

## `sources/bpf-next/drivers/usb/storage/unusual_sddr09.h`
- Purpose: unusual-device table for SanDisk SDDR-09 and related SmartMedia readers.
- Important entries: multiple Sandisk/Olympus/Microtech IDs with `USB_PR_EUSB_SDDR09` or `USB_PR_DPCM_USB`, some with explicit init hooks.
- Dependencies: gated by `CONFIG_USB_STORAGE_SDDR09{,_MODULE}`.
- Integration role: feeds special transport/initializer selection for these readers and prevents generic binding where needed.
- Risk/study note: same vendor/product may appear elsewhere under `NO_SDDR09`; config gating determines whether they belong to a dedicated subdriver or generic unusual table.

## `sources/bpf-next/drivers/usb/storage/unusual_sddr55.h`
- Purpose: unusual-device table for SDDR-55 SmartMedia readers.
- Important entries: Datafab/Acomdata/Sandisk IDs using `USB_PR_SDDR55`; one entry sets `US_FL_FIX_INQUIRY`.
- Dependencies: gated by `CONFIG_USB_STORAGE_SDDR55{,_MODULE}`.
- Integration role: dedicated ownership and protocol selection for the SDDR55 path.
- Risk/study note: mixed branding shows the transport is chip-family-based, not vendor-based.

## `sources/bpf-next/drivers/usb/storage/unusual_uas.h`
- Purpose: unusual-device table specific to the UAS driver.
- Important entries: mostly quirk flags like `US_FL_IGNORE_UAS`, `US_FL_NO_REPORT_OPCODES`, `US_FL_NO_ATA_1X`, `US_FL_BROKEN_FUA`, `US_FL_ALWAYS_SYNC`, `US_FL_NO_REPORT_LUNS`.
- Dependencies: included by `uas.c` and also conditionally from `unusual_devs.h`; requires includer-defined `UNUSUAL_DEV`.
- Integration role: contributes UAS USB ID matches and carries UAS-specific device policy, especially when hardware must fall back to BOT or restrict certain SCSI features.
- Risks: `US_FL_IGNORE_UAS` directly changes which kernel driver binds; this file materially decides transport architecture for matching devices.
- Study notes: some devices appear in both BOT and UAS tables with different quirks, reflecting transport-specific failure modes.

## `sources/bpf-next/drivers/usb/storage/unusual_usbat.h`
- Purpose: unusual-device table for USBAT-based devices and writers.
- Important entries: HP CD writers with `init_usbat_cd`, Shuttle/SCM and Sandisk flash devices with `init_usbat_flash`, some `US_FL_SINGLE_LUN`.
- Dependencies: gated by `CONFIG_USB_STORAGE_USBAT{,_MODULE}`.
- Integration role: routes matched hardware to the USBAT-specific initialization and transport expectations.
- Risk/study note: different init hooks within one chip family imply materially different device classes behind the same transport family.

## `sources/bpf-next/drivers/usb/storage/usb.c`
- Purpose: main usb-storage core driver: module parameters, unusual-device metadata table, PM/reset hooks, probe/disconnect lifecycle, device/resource setup, control thread, quirk parsing, and SCSI host scan scheduling.
- Important symbols/configuration: `delay_use` module param with custom parser/formatter, `quirks` param, `us_unusual_dev_list`, `usb_stor_control_thread()`, `usb_stor_adjust_quirks()`, `usb_stor_probe1()/probe2()`, `storage_probe()`, `usb_storage_driver`.
- Dependencies: `usb.h`, `transport.h`, `protocol.h`, `scsiglue.h`, `initializers.h`, optional `uas-detect.h`, and `usual-tables.c`’s `usb_storage_usb_ids`.
- Integration role: central orchestration layer that interprets `unusual_devs.h`, configures transport/protocol function pointers, owns `struct us_data`, starts the per-device control kthread, and hands devices to the SCSI core.
- Risks: the `quirks=` parser overrides kernel tables at runtime using single-letter flags; this is powerful and easy to misconfigure.
- Risks: probe is split into `probe1` and `probe2`; callers must ensure transport/protocol callbacks are set before `probe2`, or host setup fails.
- Risks: the control thread serializes one SCSI command via `us->srb`; abort and disconnect semantics depend on `dev_mutex`, host lock usage, and completion signaling matching transport-layer expectations.
- Study notes: generic usb-storage declines devices that `uas_use_uas_driver()` accepts, and also ignores devices listed by subdriver-specific tables via `usb_usual_ignore_device()`.

## `sources/bpf-next/drivers/usb/storage/usb.h`
- Purpose: core internal header defining `struct us_data`, unusual-device metadata, dynamic flags, callback types, and shared usb-storage APIs/macros.
- Important symbols: `struct us_unusual_dev`, `struct us_data`, `US_FLIDX_*` dynamic bit indices, `US_IOBUF_SIZE`, `US_SENSE_SIZE`, `module_usb_stor_driver`.
- Dependencies: USB, usb_usual, block, completion, mutex, workqueue, and SCSI host headers.
- Integration role: shared contract across usb-storage core, transports, protocols, and initializers; all major files manipulate `struct us_data`.
- Risks: `struct us_data` layout is effectively an internal ABI within the subsystem; fields like `fflags`, `dflags`, pipe caches, `current_urb`, `iobuf`, and sync primitives are assumed by many files.
- Study notes: `module_usb_stor_driver()` wraps host-template initialization plus USB driver registration, so subdrivers can share the core infrastructure.

## `sources/bpf-next/drivers/usb/storage/usual-tables.c`
- Purpose: builds the exported USB ID table and a separate ignore list for subdriver-owned devices from the unusual-device header fragments.
- Important symbols: `usb_storage_usb_ids[]`, `ignore_ids[]`, `usb_usual_ignore_device()`.
- Dependencies: `unusual_devs.h` plus the many `unusual_*.h` fragments; macro redefinition is used to materialize different table shapes from the same headers.
- Integration role: `usb_storage_usb_ids` is the usb-storage driver match table; `ignore_ids` prevents generic usb-storage from binding hardware owned by specialized transport subdrivers.
- Risks: table generation is entirely macro-driven, so header ordering and conditional compilation determine runtime matching behavior.
- Study notes: the ignore list uses only VID/PID/bcd ranges, not quirks, because its sole job is ownership arbitration.

## `sources/bpf-next/drivers/usb/typec/Kconfig`
- Purpose: Kconfig menu for the USB Type-C subsystem and several controller drivers.
- Important configuration: top-level `TYPEC` tristate; subordinate `source` inclusions for `tcpm`, `ucsi`, `tipd`, `mux`, and `altmodes`; individual driver options like `TYPEC_ANX7411`, `TYPEC_RT1719`, `TYPEC_HD3SS3220`, `TYPEC_STUSB160X`, `TYPEC_WUSB3801`.
- Dependencies: many entries depend on `I2C`, `USB_ROLE_SWITCH`, `POWER_SUPPLY`, or select `REGMAP_I2C`.
- Integration role: build-time entry point deciding whether Type-C class/core and controller-specific drivers are compiled.
- Risk/study note: the help text distinguishes hardware that needs OS-managed state machines versus autonomous controllers; that policy matters when deciding whether the class is needed at all.

## `sources/bpf-next/drivers/usb/typec/Makefile`
- Purpose: build rules for the Type-C core, subdirectories, and controller drivers.
- Important configuration mapping: `typec-y := class.o mux.o bus.o pd.o retimer.o mode_selection.o`; conditional objects for ACPI port mapping and specific controllers.
- Dependencies: object inclusion is keyed to Kconfig symbols such as `CONFIG_TYPEC`, `CONFIG_TYPEC_TCPM`, `CONFIG_TYPEC_UCSI`, `CONFIG_TYPEC_TPS6598X`, and controller-specific symbols.
- Integration role: ties Kconfig results to compilation units and subdirectories (`altmodes/`, `tcpm/`, `ucsi/`, `tipd/`, `mux/`).
- Risk/study note: `tipd/` is gated by `CONFIG_TYPEC_TPS6598X`, not a generic “TIPD” symbol, so that directory is narrower than its name suggests.

## `sources/bpf-next/drivers/usb/typec/altmodes/Kconfig`
- Purpose: Kconfig menu for Type-C Alternate Mode drivers.
- Important configuration: `TYPEC_DP_ALTMODE`, `TYPEC_NVIDIA_ALTMODE`, `TYPEC_TBT_ALTMODE`.
- Dependencies: DisplayPort altmode depends on `DRM`; NVIDIA altmode depends on `TYPEC_DP_ALTMODE`; Thunderbolt altmode has no extra dependency shown here.
- Integration role: controls compilation of altmode protocol drivers layered atop the Type-C core.
- Risk/study note: NVIDIA altmode is explicitly a specialization of the DP altmode path, not an independent protocol stack.

## `sources/bpf-next/drivers/usb/typec/altmodes/Makefile`
- Purpose: build rules for alternate mode drivers.
- Important mapping: `typec_displayport.o` from `displayport.o`, `typec_nvidia.o` from `nvidia.o`, `typec_thunderbolt.o` from `thunderbolt.o`.
- Dependencies: conditional on `CONFIG_TYPEC_*_ALTMODE`.
- Integration role: creates separate modules per alternate mode family.
- Risk/study note: the object naming shows the exported module names userspace will see.

## `sources/bpf-next/drivers/usb/typec/altmodes/displayport.c`
- Purpose: Type-C DisplayPort Alternate Mode driver implementing enter/configure/exit state machine, attention handling, HPD propagation, cable-SOP’ support, and sysfs-facing configuration controls.
- Important symbols: `struct dp_altmode`, `enum dp_state`, `dp_altmode_status_update()`, `dp_altmode_configure()`, `dp_altmode_work()`, `dp_altmode_vdm()`, sysfs attrs `configuration`, `pin_assignment`, `hpd`, `irq_hpd`.
- Dependencies: Type-C altmode APIs, PD VDO helpers, DP-specific macros (`typec_dp.h`), DRM out-of-band hotplug notifications, fwnode/property APIs.
- Integration role: registers as a `typec_altmode_driver` for `USB_TYPEC_DP_SID`, optionally coordinates with a cable plug altmode, and reports modal state changes to the Type-C core and DRM.
- Risks: state handling is asynchronous and dual-ended. `dp->state`, `pending_hpd`, and `pending_irq_hpd` exist to avoid losing HPD/IRQ events during the window before pin assignment is configured.
- Risks: configuration selection merges partner, port, and optional active-cable capabilities; bad pin-assignment computation yields failed DP negotiation or wrong USB/DP multiplexing.
- Risks: sysfs setters can issue active reconfiguration VDMs and return `-EBUSY` while state work is in progress, so userspace-visible behavior is explicitly serialized by `dp->lock`.
- Study notes: if SOP’ configuration fails, the driver drops `plug_prime` and retries without cable participation; this is a graceful downgrade path for partial implementations.

## `sources/bpf-next/drivers/usb/typec/altmodes/displayport.h`
- Purpose: small wrapper header exposing `dp_altmode_probe()` / `dp_altmode_remove()` with a stubbed-out fallback.
- Important symbols: real prototypes when `CONFIG_TYPEC_DP_ALTMODE` is enabled; inline `-ENOTSUPP` / no-op stubs otherwise.
- Dependencies: assumes `struct typec_altmode` and `-ENOTSUPP` are available via includers.
- Integration role: lets other altmode drivers reuse the DP implementation without hard depending on link-time presence.
- Risk/study note: this is a compile-time indirection layer used by `nvidia.c`.

## `sources/bpf-next/drivers/usb/typec/altmodes/nvidia.c`
- Purpose: thin NVIDIA VirtualLink altmode wrapper delegating to the DisplayPort altmode implementation.
- Important symbols: `nvidia_altmode_probe()`, `nvidia_altmode_remove()`, `nvidia_altmode_driver`.
- Dependencies: `USB_TYPEC_NVIDIA_VLINK_SID`, Type-C altmode APIs, and `displayport.h`.
- Integration role: binds to NVIDIA’s SVID and reuses DP altmode behavior for supported devices.
- Risk/study note: this file intentionally contains almost no protocol logic; it is an SVID gate plus delegation layer.

## `sources/bpf-next/drivers/usb/typec/altmodes/thunderbolt.c`
- Purpose: Type-C Thunderbolt 3 Alternate Mode driver implementing ordered enter/exit across SOP, SOP’, SOP”, cable discovery, and modal notifications.
- Important symbols: `struct tbt_altmode`, `enum tbt_state`, `tbt_ready()`, `tbt_enter_modes_ordered()`, `tbt_altmode_vdm()`, `tbt_cable_altmode_vdm()`, `tbt_altmode_activate()`.
- Dependencies: Type-C altmode/cable APIs, PD VDO helpers, Thunderbolt VDO macros from `typec_tbt.h`, workqueues, mutexes.
- Integration role: registers as a `typec_altmode_driver` for `USB_TYPEC_TBT_SID`, discovers eMarker cable state, prepares `enter_vdo`, and coordinates port plus cable altmode transactions.
- Risks: ordering is the key behavior. Entry follows SOP’ -> SOP” -> port; exit reverses that. State bugs here would leave cable/port mode activation mismatched.
- Risks: the driver tolerates absent SOP’/SOP” plugs and falls back to port-only entry, but only after cleaning up held plug refs; that downgrade path is easy to get wrong.
- Study notes: `tbt_ready()` caches cable/plugs and constructs `enter_vdo` from both port and cable characteristics, including active/passive, speed, retimer, optical, and link-training bits.
