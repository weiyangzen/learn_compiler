## `sources/bpf-next/drivers/block/zram/zram_drv.c`
- Purpose: core zram block driver implementing a RAM-backed compressed block device with optional writeback to a backing block device, optional multi-compressor recompression, sysfs/debugfs control paths, and dynamic device hot-add/hot-remove.
- Important symbols/configuration: `slot_lock/slot_trylock/slot_unlock` provide per-page-table entry locking via a bit in `zram_table_entry`; `slot_free`, `zram_read_page`, `zram_write_page`, `zram_bio_read/write/discard`, and `zram_submit_bio` are the main data-path operations; `disksize_store`, `reset_store`, `comp_algorithm_store`, `algorithm_params_store`, `writeback_store`, and `recompress_store` are the main control-plane sysfs entry points; behavior is heavily gated by `CONFIG_ZRAM_WRITEBACK`, `CONFIG_ZRAM_MULTI_COMP`, `CONFIG_ZRAM_MEMORY_TRACKING`, and `CONFIG_ZRAM_TRACK_ENTRY_ACTIME`.
- Dependencies: block layer (`gendisk`, `bio`, queue limits, `block_device_operations`), zsmalloc (`zs_*` pool/object APIs), compression backend abstraction (`zcomp_*`), sysfs/debugfs, CPU hotplug callbacks for compressor streams, optional kernel file loading for compressor dictionaries, and optional backing block device I/O.
- Integration role: this file wires zram into Linux as a block driver, exposes runtime configuration via `/sys/block/zram*` and class-level control via `zram-control`, manages compressor lifecycle, and bridges compressed-memory storage with normal block I/O semantics.
- Risks: correctness depends on subtle slot-state transitions between in-memory, same-filled, huge/incompressible, writeback, and post-processing states; writeback paths intentionally drop slot locks and must revalidate flags; partial I/O allocates temporary pages and has different sync/async backing-device behavior; sysfs parsing is permissive/legacy in places (`writeback_store`), so interface semantics matter; stats updates are distributed and easy to desynchronize if modified.
- Study notes: track one slot lifecycle end-to-end through `zram_write_page` -> table flags/handle updates -> `zram_read_page`/`slot_free`; separately trace writeback (`scan_slots_for_writeback`, `zram_writeback_slots`, `zram_writeback_complete`) and recompression (`scan_slots_for_recompress`, `recompress_slot`) since those are the most stateful subsystems.

## `sources/bpf-next/drivers/block/zram/zram_drv.h`
- Purpose: shared zram driver definitions for geometry constants, flag packing, per-slot metadata, statistics, compressor slot counts, and the top-level `struct zram`.
- Important symbols/configuration: `ZRAM_FLAG_SHIFT` packs object size into lower bits of `attr.flags` and reserves upper bits for `enum zram_pageflags`; `ZRAM_COMP_PRIORITY_MASK` plus `ZRAM_COMP_PRIORITY_BIT1/2` encode compressor priority in the same flag word; `ZRAM_MAX_COMPS` expands from 1 to 4 under `CONFIG_ZRAM_MULTI_COMP`; `struct zram_table_entry` stores either `handle`/flags or uses the same word as a bitlock; `struct zram` conditionally grows with writeback and debugfs fields.
- Dependencies: Linux rwsem and zsmalloc types, plus `zcomp.h` for compressor backend objects and parameter structs.
- Integration role: defines the ABI between `zram_drv.c` and the unseen compressor backend code; its compact layout is central to memory efficiency because there is one table entry per virtual zram page.
- Risks: the union between `__lock` and `attr.flags` makes locking/layout assumptions very tight; any expansion of page flags or compressor priority encoding must preserve `BUILD_BUG_ON(__NR_ZRAM_PAGEFLAGS ...)`; conditional fields mean code must remain aligned with Kconfig feature combinations.
- Study notes: understand `attr.flags` bit layout first; most helper logic in `zram_drv.c` is just read/write accessors over this packed format.

## `sources/bpf-next/drivers/bluetooth/Kconfig`
- Purpose: build-time configuration menu for Bluetooth transport/device drivers under `drivers/bluetooth`.
- Important symbols/configuration: top-level transport selections include `BT_HCIBTUSB`, `BT_HCIBTSDIO`, `BT_HCIUART`, multiple UART protocol toggles (`BT_HCIUART_H4`, `..._3WIRE`, `..._BCM`, `..._QCA`, etc.), firmware helper drivers (`BT_ATH3K`, `BT_BCM`, `BT_RTL`, `BT_MTK`, `BT_QCA`, `BT_INTEL`), and bus-specific device drivers like `BT_HCIBCM203X`, `BT_HCIBFUSB`, `BT_HCIBPA10X`, `BT_HCIBLUECARD`, `BT_HCIBT3C`.
- Dependencies: USB, MMC, PCI, PCMCIA, TTY, `SERIAL_DEV_BUS`, `GPIOLIB`, `FW_LOADER`, `NVMEM`, `POWER_SEQUENCING`, etc.; several symbols `select` helper libraries or vendor support modules.
- Integration role: this file controls which objects from the Makefile are built and which helper libraries become link dependencies; it also encodes transport/vendor relationships, e.g. `BT_HCIBTUSB_BCM` selecting `BT_BCM`.
- Risks: many options are coupled through `depends on` and `select`; a wrong config can silently exclude protocol files from composite drivers such as `hci_uart`; default settings vary, so feature presence differs substantially by build.
- Study notes: read this together with the Makefile; Kconfig defines feature topology, while the Makefile shows how those toggles map to compilation units.

## `sources/bpf-next/drivers/bluetooth/Makefile`
- Purpose: maps Bluetooth Kconfig symbols to driver objects and composite module object lists.
- Important symbols/configuration: one-to-one module mappings such as `obj-$(CONFIG_BT_HCIBFUSB) += bfusb.o`; helper/vendor objects like `obj-$(CONFIG_BT_BCM) += btbcm.o`; composite builds `btmrvl-y := ...` and `hci_uart-y := ...` with protocol files appended conditionally.
- Dependencies: relies entirely on Kconfig symbols defined in the sibling `Kconfig`; `hci_uart` composition reflects protocol feature toggles and serdev support.
- Integration role: the build graph here explains linkage boundaries: e.g. `btintel_pcie.o` links with `btintel.o`, while `hci_uart.o` is a stitched module from multiple protocol files.
- Risks: protocol support can disappear from `hci_uart` without obvious source changes if config toggles change; helper libraries like `btbcm.o` are built independently and shared by multiple transports.
- Study notes: use this file to answer “where does this `.c` get pulled in?” and “is this code a standalone driver or a helper linked into others?”

## `sources/bpf-next/drivers/bluetooth/ath3k.c`
- Purpose: USB firmware loader for Atheros AR30xx controllers, especially AR3011/AR3012 devices needing patch/sysconfig download before normal operation.
- Important symbols/configuration: `ath3k_table` and `ath3k_blist_tbl` enumerate supported VID/PIDs and identify AR3012-class devices via `BTUSB_ATH3012`; `ath3k_load_firmware`, `ath3k_load_fwfile`, `ath3k_load_patch`, `ath3k_load_syscfg`, and `ath3k_set_normal_mode` implement the firmware state machine; USB vendor requests include `ATH3K_DNLOAD`, `ATH3K_GETSTATE`, `ATH3K_GETVERSION`, and `ATH3K_SET_NORMAL_MODE`.
- Dependencies: USB control/bulk transfer APIs, firmware loader, Bluetooth logging helpers, little-endian helpers, and device-specific DFU-like firmware formats in `ar3k/...`.
- Integration role: it is not the HCI transport itself; it prepares hardware so the generic USB Bluetooth transport stack can later bind to the post-download device identity/state.
- Risks: firmware filename derivation depends on ROM/build version and reference clock; `ath3k_switch_pid()` changes USB identity after firmware load; AR3012 probe short-circuits on newer `bcdDevice` values; failures during patch/syscfg sequencing leave the device mid-initialization.
- Study notes: probe path splits cleanly into “legacy single firmware blob” vs “AR3012 patch + syscfg + normal mode + PID switch”; that bifurcation is the main behavior to remember.

## `sources/bpf-next/drivers/bluetooth/bcm203x.c`
- Purpose: Broadcom BCM2033 “Blutonium” USB firmware loader using a URB-driven staged download protocol.
- Important symbols/configuration: `struct bcm203x_data` holds driver state, firmware buffers, URB/work items, and a simple enum-like `state`; `bcm203x_complete` drives the protocol through `BCM203X_LOAD_MINIDRV` -> `SELECT_MEMORY` -> `CHECK_MEMORY` -> `LOAD_FIRMWARE` -> `CHECK_FIRMWARE` -> `RESET`; `bcm203x_probe` fetches `BCM2033-MD.hex` and `BCM2033-FW.bin`.
- Dependencies: USB URBs and workqueues, firmware loader, Bluetooth logging, atomics for shutdown, and fixed endpoints `0x81`/`0x02`.
- Integration role: like `ath3k.c`, this is a firmware staging driver rather than a full HCI transport; it boots the controller into a usable firmware state.
- Risks: the state machine lives in URB completion context and assumes specific single-byte acknowledgements (`'#'`, `'.'`); probe manually allocates resources with mixed devm/manual lifetime, so disconnect/shutdown ordering matters; no retry logic on firmware chunk failures.
- Study notes: treat it as an asynchronous downloader with workqueue-inserted timing gaps, not a normal data transport driver.

## `sources/bpf-next/drivers/bluetooth/bfusb.c`
- Purpose: AVM BlueFRITZ! USB HCI transport driver, including initial firmware load and a custom block-framed bulk transport.
- Important symbols/configuration: `struct bfusb_data` owns queues, locks, URB recycling, pending/completed transmit tracking, and packet reassembly state; `bfusb_load_firmware` switches USB configurations to bootstrap the device using `bfubase.frm`; `bfusb_send_frame` packetizes HCI frames into BFUSB blocks with 3-byte headers; `bfusb_recv_block` and `bfusb_rx_complete` reconstruct HCI event/ACL/SCO packets.
- Dependencies: USB bulk/control URBs, firmware loader, sk_buff queues, Bluetooth HCI core, and device-specific framing rules (`BFUSB_MAX_BLOCK_SIZE`, block header flags).
- Integration role: unlike `ath3k`/`bcm203x`, this is a full HCI transport registering an `hci_dev`; after firmware load it handles runtime TX/RX over USB bulk endpoints.
- Risks: TX/RX paths use read/write locks and multiple skb queues; framing bugs can corrupt reassembly; firmware load manipulates `udev->toggle[]` and USB configurations directly; error handling often falls back to `-EIO`, obscuring root cause.
- Study notes: separate the driver into two phases: pre-HCI firmware bootstrap, then steady-state framed HCI transport with URB recycling.

## `sources/bpf-next/drivers/bluetooth/bluecard_cs.c`
- Purpose: PCMCIA HCI driver for Anycom BlueCard devices using direct I/O register access, dual TX/RX buffers, and LED control.
- Important symbols/configuration: `struct bluecard_info` stores PCMCIA device state, HCI device, timer-backed LED state, TX queue, RX state machine, and cached control register; register constants (`REG_COMMAND`, `REG_CONTROL`, `REG_INTERRUPT`, etc.) describe the card/FPGA interface; `bluecard_write_wakeup`, `bluecard_receive`, and `bluecard_interrupt` implement the transport; `bluecard_hci_set_baud_rate` sends a vendor HCI command and changes local hardware baud settings using special pseudo packet types `PKT_BAUD_RATE_*`.
- Dependencies: PCMCIA core, raw port I/O, timers, sk_buffs, Bluetooth HCI core, and shared IRQ handling.
- Integration role: full HCI transport for legacy PC Card hardware; probe/config allocates I/O/IRQ resources, brings up the FPGA/baseband, then registers an `hci_dev`.
- Risks: timing-sensitive hardware programming (`msleep`, `mdelay`), implicit semantics in status bits, and mixed use of pseudo packet types for baud changes; interrupt path toggles hardware interrupt enable directly and assumes port I/O is valid while the card is present.
- Study notes: the initialization sequence in `bluecard_open` is the best entry point; the runtime path is otherwise a straightforward interrupt-driven HCI framing state machine.

## `sources/bpf-next/drivers/bluetooth/bpa10x.c`
- Purpose: USB HCI transport for Digianswer/Tektronix BPA 100/105 sniffers, using HCI UART H4-style parsing over USB endpoints and supporting diagnostic/vendor packets.
- Important symbols/configuration: `struct bpa10x_data` holds HCI device, USB anchors, two RX reassembly skbs (indexed by interrupt vs bulk pipe), and an embedded `hci_uart` parser context; `bpa10x_recv_pkts` extends H4 parsing with a `HCI_VENDOR_PKT`; `bpa10x_open` submits one interrupt and one bulk RX URB; `bpa10x_setup` reads a revision string via vendor command `0xfc0e`; `bpa10x_set_diag` toggles sniffer mode.
- Dependencies: USB URBs/anchors, Bluetooth HCI core, H4 receive parser from `hci_uart.h`, and synchronous HCI command helpers.
- Integration role: full HCI USB driver, but architecturally it reuses UART/H4 packet parsing rather than implementing a custom USB framing layer.
- Risks: RX state is split across two `rx_skb` slots keyed by `usb_pipebulk()`; malformed vendor packets are handled via `hci_recv_diag`; transmit path prepends packet type and uses vendor control URBs for commands but bulk URBs for ACL/SCO, so endpoint semantics are transport-specific.
- Study notes: this file is a good example of transport reuse: USB carriage, H4 parser, HCI core registration, and vendor diagnostics are cleanly layered.

## `sources/bpf-next/drivers/bluetooth/bt3c_cs.c`
- Purpose: PCMCIA HCI driver for 3Com Bluetooth cards, including firmware download from `BT3CPCC.bin` and a register/FIFO-based transport.
- Important symbols/configuration: `struct bt3c_info` tracks PCMCIA resources, HCI device, spinlock, TX queue, and RX packet assembly state; low-level helpers `bt3c_address`, `bt3c_put`, `bt3c_read`, `bt3c_io_write` expose the odd register interface; `bt3c_load_firmware` parses firmware records from text-like `S3` records and writes them into card memory; `bt3c_interrupt`, `bt3c_receive`, and `bt3c_write_wakeup` handle steady-state transport.
- Dependencies: PCMCIA, raw I/O, firmware loader, Bluetooth HCI core, and interrupt-driven FIFOs/register windows.
- Integration role: this is both a firmware loader and an HCI transport for legacy 3Com PC Cards; successful PCMCIA config leads to firmware upload, boot, delay, and `hci_dev` registration.
- Risks: firmware parsing is strict and manual, with checksum/address validation but little recovery; TX wakeup only sends one dequeued skb per call and relies on interrupt completion to clear `XMIT_SENDING`; hardware interaction is timing-sensitive and register meanings are undocumented outside the code.
- Study notes: study `bt3c_load_firmware` separately from the runtime HCI path; the firmware format handling is the most specialized logic in the file.

## `sources/bpf-next/drivers/bluetooth/btbcm.c`
- Purpose: shared Broadcom Bluetooth helper library for patchram firmware loading, device identity validation, controller info reporting, and post-init setup across USB/UART transports.
- Important symbols/configuration: `btbcm_check_bdaddr` flags known default/invalid Broadcom addresses and optionally repairs from EFI; `btbcm_patchram` interprets a `.hcd` firmware image as a sequence of HCI commands after `0xfc2e` “Download Minidrv”; `btbcm_initialize` performs reset, version/info discovery, firmware filename selection, and optional patch loading; `btbcm_finalize` reruns initialization after patch and sets quirks; helper readers fetch local version/name, verbose config, controller features, and USB product info.
- Dependencies: HCI synchronous command path (`__hci_cmd_sync`), firmware loader, DMI, optional EFI runtime services, optional OF root compatible string lookup for board-specific firmware suffixes, and the declarations in `btbcm.h`.
- Integration role: transport drivers can call `btbcm_setup_patchram`, `btbcm_setup_apple`, or lower-level initialize/finalize helpers instead of reimplementing Broadcom-specific bring-up; firmware filename selection incorporates bus type, chip subversion, USB VID/PID, and optional board name.
- Risks: firmware lookup logic is order-sensitive and only tries a bounded set of names; invalid-BDADDR detection relies on a hardcoded table of factory/default addresses; some informational reads are skipped under `use_autobaud_mode`; patch load success is soft-failed into log messages rather than always aborting.
- Study notes: `btbcm_initialize` is the central function; read it as a policy engine deciding “reset, identify, choose firmware, maybe load, maybe print info” for many Broadcom transports.

## `sources/bpf-next/drivers/bluetooth/btbcm.h`
- Purpose: Broadcom Bluetooth helper interface and packed command payload definitions shared by Broadcom transport drivers.
- Important symbols/configuration: packed structs model vendor command payloads such as `bcm_update_uart_baud_rate`, `bcm_write_uart_clock_setting`, `bcm_set_sleep_mode`, `bcm_set_pcm_int_params`, and `bcm_set_pcm_format_params`; function declarations are available only when `CONFIG_BT_BCM` is enabled, otherwise stubbed.
- Dependencies: expects Bluetooth core types like `struct hci_dev`, `bdaddr_t`, and `struct firmware` from includers; compile-time behavior hinges on `IS_ENABLED(CONFIG_BT_BCM)`.
- Integration role: provides a stable helper API layer for Broadcom-capable transports and keeps payload layouts centralized instead of duplicating vendor command definitions.
- Risks: callers must match these packed layouts exactly to vendor HCI command expectations; stubbed no-op/`-EOPNOTSUPP` behavior under disabled config can hide missing build dependencies if not checked carefully by callers.
- Study notes: this header is mainly about interface shape; the meaningful behavior lives in `btbcm.c`, but these structs tell you what Broadcom vendor command payloads look like.
