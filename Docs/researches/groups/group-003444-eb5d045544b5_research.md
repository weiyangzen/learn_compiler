## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusbvga.c`
- Purpose: full USB misc driver for SiS315-based USB2VGA dongles, exposing a character device that lets userspace access pseudo PCI I/O, MMIO, VRAM, and a small ioctl control API, while also performing low-level graphics-device bring-up.
- Important symbols: `struct sisusb_usb_data` is the central device state; transport helpers are `sisusb_send_bulk_msg()`, `sisusb_recv_bulk_msg()`, `sisusb_send_packet()`, `sisusb_send_bridge_packet()`; memory/IO access is layered through `sisusb_{read,write}_memio_{byte,word,24bit,long}` and bulk variants; device init is `sisusb_init_gfxdevice()` + `sisusb_init_gfxcore()`.
- USB transport model: multiple outbound URBs are tracked with `urbstatus[]`, `SU_URB_BUSY`, `SU_URB_ALLOC`, waitqueue `wait_q`, and completion callbacks `sisusb_bulk_completeout/in`. `SISUSB_DONTSYNC` changes behavior by preferring async write submission but forcing synchronization before reads/command packets.
- Hardware init role: the file contains most of the bridge/GPU programming logic, including PCI BAR setup, RAM width/size probing, register table programming for a default 640x480 mode, VRAM clear, and bridge register “magic” sequences. This is not just transport; it owns the board bring-up policy.
- Userspace ABI: `read()`/`write()` interpret `*ppos` as pseudo regions (`SISUSB_PCI_PSEUDO_*`) for I/O ports, VRAM, MMIO, and PCI config. `ioctl()` supports `SISUSB_GET_CONFIG_SIZE`, `SISUSB_GET_CONFIG`, and `SISUSB_COMMAND`; `sisusb_handle_command()` implements indexed-register and screen-clear operations.
- Dependencies/integration: depends heavily on USB core (`usb_bulk_msg`, URBs, class driver minors), kernel usercopy APIs, and register/constant definitions from `sisusb.h`. Probe validates required bulk endpoints, allocates buffers/URBs, optionally early-inits the graphics device, and registers a `/dev/sisusbvga%d` node.
- Risks: many return paths collapse partial progress into `-EIO`; bulk write/read loops rely on timeout/retry behavior and manual state flags; a lot of hardware programming uses magic constants with limited validation; endianness is handled carefully but conditionally, so cross-arch correctness is a major study point.
- Study notes: read this file in layers: URB state machine, packet protocol, mem/io accessors, VRAM bulk paths, then init/probe/open/ioctl flows. The VRAM/MMIO pseudo-file semantics and the RAM-detection logic are the most nontrivial parts.

## `sources/bpf-next/drivers/usb/misc/trancevibrator.c`
- Purpose: minimal USB driver for the PlayStation 2 Trance Vibrator, exposing one writable sysfs knob for motor speed.
- Important symbols: `struct trancevibrator` stores `udev` and cached `speed`; `DEVICE_ATTR_RW(speed)` defines the interface; `speed_store()` clamps input to `[0,255]` and sends USB vendor control request `0x01`.
- Userspace interface: sysfs attribute `speed` under the USB interface device. `speed_show()` returns cached state; `speed_store()` updates hardware and rolls back the cache on transfer failure.
- Dependencies/integration: pure USB misc driver with `usb_control_msg()` on endpoint 0; no char device, no URBs, no PM logic. Probe only allocates state and binds it to interface data.
- Risks: no explicit locking around `speed`; concurrent sysfs writes could race on the cached value. The driver assumes the vendor request is synchronous enough that a simple cache rollback is sufficient.
- Study notes: useful as a very small example of a sysfs-only USB function driver. The main behavior is the `usb_control_msg()` request shape: vendor request, `USB_DIR_OUT | USB_TYPE_VENDOR | USB_RECIP_OTHER`, value = speed.

## `sources/bpf-next/drivers/usb/misc/usb-ljca.c`
- Purpose: USB transport and enumeration driver for Intel La Jolla Cove Adapter, creating auxiliary devices for GPIO/I2C/SPI clients discovered from firmware.
- Important symbols: `struct ljca_adapter` holds USB pipes, RX URB, TX/RX buffers, synchronization (`spinlock`, `mutex`, `completion`), client list, and disconnect state. Public client-facing helpers are `ljca_transfer()`, `ljca_transfer_noack()`, `ljca_register_event_cb()`, and `ljca_unregister_event_cb()`.
- Protocol model: firmware messages use packed `struct ljca_msg { type, cmd, flags, len, data[] }` with `LJCA_ACK_FLAG`, `LJCA_RESP_FLAG`, `LJCA_CMPL_FLAG`. `ljca_send()` serializes command submission, copies payload into `tx_buf`, optionally waits for ack via `cmd_completion`, and `ljca_recv()` continuously resubmits the RX URB.
- Enumeration flow: `ljca_enumerate_clients()` performs `ljca_reset_handshake()`, then queries GPIO/I2C/SPI descriptors using management commands and turns each descriptor into an auxiliary device via `ljca_new_client_device()`.
- ACPI integration: `ljca_auxdev_acpi_bind()` maps auxiliary children to ACPI companions using `_HID`/UID heuristics rather than `_ADR`, with special handling for BIOS quirks and split-parent searches.
- Dependencies/integration: depends on `linux/usb/ljca.h` for client-facing structs/constants, auxiliary bus, ACPI companion assignment, bitmap helpers, and runtime PM (`usb_autopm_get_interface`, autosuspend enablement).
- Risks: command matching only checks `type` and `cmd`, so same-type concurrent operations are prevented by the adapter mutex rather than protocol IDs; RX path blindly resubmits URBs after most errors; enumeration failure tears down all clients immediately by marking `disconnect`.
- Study notes: this file is primarily a message broker plus device enumerator. Focus on `ljca_send()`/`ljca_recv()` first, then the descriptor parsers and auxiliary device creation path.

## `sources/bpf-next/drivers/usb/misc/usb251xb.c`
- Purpose: configuration driver for Microchip USB251xB/USB2422/USB2517 hub controllers over SMBus or as a platform-only reset/power sequencer.
- Important symbols: `struct usb251xb` mirrors the entire hub configuration register set plus control resources (`i2c`, regulator, reset GPIO). `struct usb251xb_data` captures per-chip product ID, port count, LED/battery-charging support. `usb251xb_connect()` serializes the register image into 256 bytes and writes it in 16-byte SMBus blocks.
- Configuration sources: `usb251xb_get_ofdata()` parses DT properties for power mode, over-current behavior, TT mode, string descriptors, disabled/non-removable ports, current limits, timing, lane swap, and `skip-config`. Product defaults come from `usb251xb_of_match[].data`.
- Hardware sequencing: `usb251xb_reset()` toggles reset GPIO with I2C bus locking when needed; `usb251xb_connect()` either attaches immediately (`skip_config`) or writes the full register image then sets `USB251XB_STATUS_COMMAND_ATTACH`.
- Dependencies/integration: uses regulator `vdd`, optional reset GPIO, OF/DT properties, I2C SMBus block writes, and can bind both as `i2c_driver` and `platform_driver`. PM disables regulator on suspend and reconnects on resume.
- Safety logic: `usb251x_check_gpio_chip()` detects the hazardous case where the reset GPIO controller sits on the same I2C bus segment as the hub, avoiding deadlock/corrupt strap sampling during reset.
- Risks: string handling mixes ASCII length fields with UTF-16LE payload generation; register image is always 256 bytes even when many fields are unused; incorrect DT properties silently fall back to defaults in many cases, so misconfiguration may be hard to spot.
- Study notes: most of the file is register-image assembly from DT. The two most important paths are `usb251xb_get_ofdata()` and the write loop in `usb251xb_connect()`.

## `sources/bpf-next/drivers/usb/misc/usb3503.c`
- Purpose: driver for SMSC USB3503/USB3803 hub controllers, supporting I2C-register control plus GPIO-only/platform bring-up and mode switching.
- Important symbols: `struct usb3503` tracks hub mode, optional `regmap`, reference clock, disabled-port mask, and GPIOs (`bypass`, `intn`, `reset`, `connect`). Core mode transitions are `usb3503_switch_mode()` and `usb3503_connect()`.
- Mode logic: `USB3503_MODE_HUB` brings the device out of reset/bypass and then optionally programs registers; `USB3503_MODE_STANDBY` asserts reset plus bypass. `usb3503_connect()` writes `SP_ILOCK`, `PDS`, and `CFG1` if `regmap` exists, then deasserts software lock for hub connect.
- Configuration sources: platform data or DT. DT properties include `refclk-frequency`, `disabled-ports`, and `initial-mode`; clock rate determines `secondary_ref_clk`, which also affects the default `intn` GPIO level.
- Dependencies/integration: uses regmap over I2C when present, optional reference clock, GPIO descriptors, I2C and platform drivers, and simple PM ops that move the hub to standby and disable the clock on suspend.
- Risks: if disabled ports are requested without a control interface, the file only logs an error and still proceeds; `usb3503_probe()` ignores the return value of `usb3503_switch_mode()`, so a mode transition failure does not abort probe in this snippet.
- Study notes: this is a good contrast with `usb251xb.c`: much less parameterization, much more direct mode/GPIO sequencing. Pay attention to how the presence or absence of `regmap` changes behavior.

## `sources/bpf-next/drivers/usb/misc/usb4604.c`
- Purpose: small I2C driver for SMSC USB4604 HSIC hub, basically handling reset and a short connect command sequence.
- Important symbols: `struct usb4604` stores only mode, device, and reset GPIO. `usb4604_connect()` asserts reset, sends `{0xaa, 0x55, 0x00}` over I2C, and marks mode as HUB. `usb4604_switch_mode()` toggles between HUB and STANDBY.
- Configuration: DT-only `initial-mode` plus optional `reset` GPIO. Probe defaults to HUB mode if property is absent.
- Dependencies/integration: I2C client driver with simple PM callbacks; no regmap, no auxiliary devices, no runtime PM.
- Risks: very thin error handling and no retry logic; all semantics are encoded in the undocumented three-byte connect command and reset timing. If reset GPIO is absent, behavior depends entirely on transport success.
- Study notes: the file is intentionally minimal. Compare it with `usb3503.c` to see the difference between a strap/register-programmed hub and a command-triggered hub.

## `sources/bpf-next/drivers/usb/misc/usbio.c`
- Purpose: Intel USBIO bridge driver implementing a control/bulk packet protocol over USB and surfacing GPIO/I2C child functions as auxiliary devices.
- Important symbols: `struct usbio_device` owns USB interface state, separate mutex-protected control and bulk paths, TX/RX buffers, a continuously running RX URB, completion `done`, enumerated GPIO/I2C descriptors, and a client list. `struct usbio_client` wraps each auxiliary child and guards bridge detachment.
- Protocol model: control messages use `struct usbio_ctrl_packet`, bulk messages use `struct usbio_bulk_packet`, both with `USBIO_PKTFLAG_*` flags. `usbio_ctrl_msg()` handles EP0 vendor transfers; `usbio_bulk_msg()` handles request/response bulk operations with one outstanding response waited on via `done`.
- Exported API: `usbio_control_msg()`, `usbio_bulk_msg()`, `usbio_acquire()`, `usbio_release()`, `usbio_get_txrxbuf_len()`, `usbio_get_quirks()`, and `usbio_acpi_bind()` are exported in namespace `"USBIO"` for child drivers.
- Probe/init flow: discover endpoints, size buffers from endpoint maxpacket with optional quirks, start RX URB, send handshake/control commands (`HS`, protocol version, firmware version, GPIO enumeration, I2C enumeration), then create auxiliary devices with `usbio_add_client()`.
- Dependencies/integration: relies on `linux/usb/usbio.h` for protocol structs, quirks, and descriptor arrays; uses auxiliary bus, runtime PM, ACPI companion binding, and device-id-specific quirk flags like `USBIO_QUIRK_BULK_MAXP_63`.
- Risks: one shared bulk response path means higher-level callers must serialize correctly with `usbio_acquire()`/`usbio_release()`; `usbio_bulk_recv()` resubmits the URB unconditionally without checking submit errors beyond logging; disconnect completion wakes any waiter with `rxdat_len = 0`, so callers must tolerate protocol-level short/invalid reads.
- Study notes: split the file into three concerns: protocol transport, client lifetime/locking, and enumeration. The lock ordering (`client->mutex` then `usbio->bulk_mutex`) is explicitly part of the API contract.

## `sources/bpf-next/drivers/usb/misc/usblcd.c`
- Purpose: character-device USB driver for USB LCD units, supporting blocking bulk reads, async bulk writes, and two simple ioctls for hardware/driver version strings.
- Important symbols: `struct usb_lcd` stores endpoint addresses, bulk-in buffer, `kref`, write throttling semaphore `limit_sem`, anchored submitted URBs, `io_rwsem`, and disconnect state. File ops are `lcd_read`, `lcd_write`, `lcd_ioctl`, `lcd_open`, `lcd_release`.
- Data path: reads use synchronous `usb_bulk_msg()` into a shared input buffer; writes allocate a per-write coherent buffer and URB, anchor it, submit asynchronously, and free resources in `lcd_write_bulk_callback()`. `USB_LCD_CONCURRENT_WRITES` limits outstanding writes to 5.
- Userspace ABI: minor-based device node from `usb_class_driver` (`lcd%d`). `IOCTL_GET_HARD_VERSION` formats `bcdDevice`; `IOCTL_GET_DRV_VERSION` returns a fixed driver string.
- Dependencies/integration: standard USB class-driver pattern with autosuspend references in open/release, anchored URB teardown in suspend/disconnect, and endpoint discovery through `usb_find_common_endpoints()`.
- Risks: `lcd_write()` returns `count` even for async completion errors after submission; the input buffer is shared per device, so reads are serialized only by the file-level caller and `io_rwsem`; vendor matching is broad (`vendor` only) but probe hard-rejects unsupported product IDs.
- Study notes: this is a classic older-style USB char driver. The semaphore + anchor + rwsem combination is the key lifetime/concurrency pattern to understand.

## `sources/bpf-next/drivers/usb/misc/usbsevseg.c`
- Purpose: sysfs-driven driver for a USB seven-segment display, exposing attributes for power, mode, text, decimals, and text encoding mode.
- Important symbols: `struct usb_sevsegdev` caches display state (`powered`, mode bytes, decimal bitmap, text mode/text), plus PM helpers `shadow_power` and `has_interface_pm`. Hardware updates are sent by `update_display_powered()`, `update_display_mode()`, and `update_display_visual()`.
- Userspace interface: attribute group `sevseg_groups` provides `powered`, `text`, `textmode`, `decimals`, `mode_msb`, `mode_lsb`. `textmode` accepts `"raw"`, `"hex"`, or `"ascii"`.
- USB command usage: all hardware interaction is done with `usb_control_msg_send()` vendor-like requests using fixed request/value pairs. Display text is reversed before sending because the device is physically right-to-left.
- PM behavior: when powering on, the driver takes an interface autosuspend reference; on suspend it only clears `shadow_power`, and on resume/reset-resume it replays mode and visual state.
- Dependencies/integration: no character device and no URBs; purely a sysfs USB-interface driver with autosuspend awareness.
- Risks: attribute store paths have no explicit locking, so concurrent sysfs writes can race on cached state; `textmode_show()` uses repeated `strcat()` into `buf`, which is acceptable here only because the output set is fixed and small.
- Study notes: good example of a sysfs-oriented state-cache driver. Watch the distinction between `powered` and `shadow_power`: one is desired state, the other reflects whether the device is considered live for update replay.

## `sources/bpf-next/drivers/usb/misc/usbtest.c`
- Purpose: USB core/HCD test driver used through usbfs ioctls to exercise control, bulk, interrupt, isochronous, scatter-gather, halt/unlink, and alignment paths against test-capable devices or generic USB devices.
- Important symbols: `struct usbtest_param_{32,64}` define ioctl ABI; `struct usbtest_dev` caches discovered pipes/endpoints and a scratch buffer; `struct usbtest_info` describes device capabilities; `usbtest_do_ioctl()` dispatches numbered tests 0..29.
- Test infrastructure: `simple_io()` covers synchronous URB loops, `perform_sglist()` covers queued SG I/O, `test_ctrl_queue()` stresses queued control transfers and stall/short-read behavior, `unlink_*` exercises cancellation, `halt_simple()` tests endpoint halt semantics, `test_queue()` drives bulk/iso throughput-style loops.
- Endpoint/config discovery: `get_endpoints()` scans altsettings for bulk/iso/int endpoints, optionally overridden by module parameter `alt`. Generic binding can be enabled with module parameters `vendor` and `product`.
- ABI/integration: the driver exposes `.unlocked_ioctl = usbtest_ioctl` on the USB driver itself rather than a misc/class device; callers use `USBTEST_REQUEST_32` or `USBTEST_REQUEST_64` through usbfs. Timing results are returned in the ioctl struct.
- Dependencies: deep USB core API coverage, including URBs, SG requests, standard control requests, BOS/config descriptor parsing, timers, DMA-coherent buffers, and many endpoint-type helpers.
- Risks: intentionally aggressive test logic can trigger disconnect/suspend corner cases; several tests assume cooperating firmware for data pattern generation or control echo; the file itself notes locking/disconnect caveats around usbfs ioctl handling.
- Study notes: treat this as a USB test harness, not a device driver. The most useful entry points are `usbtest_do_ioctl()`, `simple_io()`, `test_ctrl_queue()`, and `test_queue()` because they define the behavioral coverage matrix.
