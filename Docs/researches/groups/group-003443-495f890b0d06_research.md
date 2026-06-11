## `sources/bpf-next/drivers/usb/misc/brcmstb-usb-pinmap.c`
- Purpose: platform driver that mirrors Broadcom USB override-register bits to GPIOs and mirrors selected GPIO inputs back into the same register block.
- Important symbols/config: `struct in_pin`, `struct out_pin`, and `struct brcmstb_usb_pinmap_data` model GPIO/register mappings; DT properties are `brcm,in-functions`, `brcm,in-masks`, `brcm,out-functions`, and `brcm,out-masks`; `sync_all_pins()` performs initial register/GPIO synchronization.
- Dependencies: platform resources, MMIO via `devm_ioremap()`, GPIO consumer API, OF property parsing, and IRQs from both the platform device and GPIO lines.
- Integration role: binds to `compatible = "brcm,usb-pinmap"`, allocates packed per-pin metadata, programs override enable bits, and installs one MMIO-origin IRQ handler plus one GPIO IRQ per input pin.
- Risks: `brcmstb_usb_pinmap_ovr_isr()` never increments `pout`, so it repeatedly checks only the first output pin; some error logs reference `pin->name`/`pout->name` before those names are populated or use the wrong variable; `devm_ioremap()` is older-style mapping rather than `devm_ioremap_resource()`, so resource validation is minimal.
- Study notes: masks are positional, not derived, so DT authoring must match the hardware register layout exactly; output-pin change acknowledgment is a set-then-clear pulse using `clr_changed_mask`.

## `sources/bpf-next/drivers/usb/misc/chaoskey.c`
- Purpose: USB driver for Altus Metrum ChaosKey and Alea I hardware RNG devices, exposing both a character device and a `hwrng` provider.
- Important symbols/config: `struct chaoskey` holds device state, `CHAOSKEY_BUF_LEN` caps packet size, `NAK_TIMEOUT` and `ALEA_FIRST_TIMEOUT` tune blocking behavior, and `chaoskey_rng_read()` gives kernel RNG priority via `rng_lock`.
- Dependencies: USB bulk IN endpoint discovery, URBs, autosuspend (`usb_autopm_get/put_interface()`), `hwrng_register()`, wait queues, and file operations for `/dev/chaoskey*`.
- Integration role: `probe()` allocates the device, registers a USB minor via `chaoskey_class`, optionally registers the hardware RNG, and uses the same shared input buffer for both kernel entropy consumers and userspace readers.
- Risks: hardware RNG registration failure is non-fatal, so the character device may exist without kernel RNG integration; the design serializes readers heavily, and timeouts are converted from `-ETIMEDOUT` to `-EAGAIN` for userspace; disconnect/open/release correctness depends on the global `chaoskey_list_lock`.
- Study notes: the Alea-specific long first-read timeout is keyed off vendor ID and reset again on resume; successful reads consume bytes from a single shared buffer tracked by `valid` and `used`.

## `sources/bpf-next/drivers/usb/misc/cypress_cy7c63.c`
- Purpose: generic USB sysfs driver for Cypress CY7C63xxx-family devices, primarily exposing simple port read/write access.
- Important symbols/config: request IDs `CYPRESS_READ_PORT`/`CYPRESS_WRITE_PORT`, port address constants, `struct cypress` with cached `port[2]`, and generated sysfs groups `port0`/`port1`.
- Dependencies: USB control transfers, interface `dev_groups`, and sysfs attribute helpers.
- Integration role: on probe it stores a tiny per-interface object and publishes two RW attributes; reads/writes call `vendor_command()` to communicate with the device firmware.
- Risks: `vendor_command()` always uses `usb_rcvctrlpipe()` plus `USB_DIR_IN`, even for write requests, so the device protocol must tolerate this unusual control-transfer shape; `read_port()` ignores command errors and returns cached port data; probe does not take an extra device reference.
- Study notes: the driver is intentionally narrow and firmware-specific; only two ports are modeled, and RAM/ROM request codes are defined but unused in this file.

## `sources/bpf-next/drivers/usb/misc/cytherm.c`
- Purpose: USB thermometer/sysfs driver for Cypress-based Elektor/demo-board hardware, exposing brightness, temperature, button, and two I/O ports.
- Important symbols/config: vendor request constants (`READ_RAM`, `WRITE_RAM`, `READ_PORT`, `WRITE_PORT`), RAM offsets such as `BRIGHTNESS`, `TEMP`, `SIGN`, and sysfs attributes `brightness`, `temp`, `button`, `port0`, `port1`.
- Dependencies: USB vendor control messages and per-interface sysfs attribute groups.
- Integration role: probe allocates `struct usb_cytherm`, sets a default cached brightness, and relies on synchronous sysfs reads/writes to talk directly to device RAM and port registers.
- Risks: `vendor_command()` always issues IN control transfers, including for writes; most show/store paths log errors but continue using `buffer[1]`; allocation failures return `0` instead of a negative errno in several sysfs methods; `simple_strtoul()` plus later `< 0` checks are inconsistent.
- Study notes: temperature formatting treats the low bit as `.0`/`.5`; the driver keeps almost no cached state aside from brightness, so observable values come straight from device RAM on each sysfs access.

## `sources/bpf-next/drivers/usb/misc/ehset.c`
- Purpose: USB test-fixture driver that triggers EHSET compliance/test modes when specially identified devices enumerate.
- Important symbols/config: product-ID constants like `TEST_SE0_NAK_PID`, `TEST_J_PID`, `TEST_PACKET_PID`, and helper `ehset_prepare_port_for_testing()` with a special hub allowlist `ehset_hub_list`.
- Dependencies: USB Chapter 11 hub control requests (`USB_PORT_FEAT_TEST`, `USB_PORT_FEAT_SUSPEND`, etc.), root-hub/parent-hub relationships, and control-message helpers `usb_control_msg_send()` / `usb_control_msg_recv()`.
- Integration role: `probe()` performs the requested test immediately based on the fixture device PID; there is no long-lived device state.
- Risks: probe is effectful and can block for 15 seconds in single-step/suspend-resume modes; the driver assumes the parent hub relationship is valid for issuing port-feature commands; `TEST_SINGLE_STEP_SET_FEATURE` explicitly fails for non-root hubs.
- Study notes: this file is procedural test orchestration, not a reusable USB function driver; matching the right vendor/product IDs is the entire trigger mechanism.

## `sources/bpf-next/drivers/usb/misc/emi26.c`
- Purpose: firmware loader for the Emagic EMI 2|6 USB audio interface before the real audio driver can bind.
- Important symbols/config: vendor/product IDs for pre-firmware devices, Anchor request codes `ANCHOR_LOAD_INTERNAL`, `ANCHOR_LOAD_EXTERNAL`, `ANCHOR_LOAD_FPGA`, `CPUCS_REG`, `FW_LOAD_SIZE`, and firmware names `emi26/loader.fw`, `emi26/bitstream.fw`, `emi26/firmware.fw`.
- Dependencies: USB control writes, Intel HEX firmware parsing via `request_ihex_firmware()` and `ihex_next_binrec()`, delays, and firmware-class infrastructure.
- Integration role: `emi26_load_firmware()` sequences CPU reset, loader upload, FPGA bitstream upload, second loader upload, external-RAM firmware upload, then internal-RAM firmware upload; `probe()` calls it and intentionally returns `-EIO` so the post-firmware personality can re-enumerate and bind elsewhere.
- Risks: `probe()` discards the loader return value and always returns `-EIO`, so callers cannot distinguish “loaded successfully” from “load failed”; firmware download relies on hard-coded timing (`msleep(250)`); address classification is only `address <= MAX_INTERNAL_ADDRESS`.
- Study notes: the flow is specific to Anchor/EZ-USB-style devices with a soft-reset register; bulking FPGA records into up to 1023-byte writes is the main performance optimization.

## `sources/bpf-next/drivers/usb/misc/emi62.c`
- Purpose: firmware loader for the Emagic EMI 6|2m, structurally similar to `emi26.c` but with compile-time firmware flavor selection.
- Important symbols/config: `FIRMWARE_FW` is chosen by the `SPDIF` preprocessor define (`emi62/spdif.fw` vs `emi62/midi.fw`); remaining request codes/reset flow mirror the EMI26 loader.
- Dependencies: same firmware/ihex/USB control infrastructure as EMI26.
- Integration role: uploads loader, FPGA bitstream, then main firmware and returns `1` from the loader on success so probe can still fail and let the real device driver claim the re-enumerated device.
- Risks: the final loop writes internal-RAM records using `ANCHOR_LOAD_EXTERNAL`, unlike `emi26.c`, which looks suspicious in the visible code; missing firmware errors fall through with minimal diagnostics compared to EMI26; `probe()` still always returns `-EIO`.
- Study notes: this file is effectively a near-fork of EMI26 with one configurable firmware path, so comparing the two is useful for spotting device-specific differences and possible copy/paste defects.

## `sources/bpf-next/drivers/usb/misc/ezusb.c`
- Purpose: shared helper library for other drivers that need to reset and download Intel HEX firmware to EZ-USB FX1 devices.
- Important symbols/config: `struct ezusb_fx_type`, built-in FX1 descriptor `ezusb_fx1`, request codes `WRITE_INT_RAM`/`WRITE_EXT_RAM`, and exported APIs `ezusb_fx1_set_reset()` and `ezusb_fx1_ihex_firmware_download()`.
- Dependencies: firmware class, Intel HEX parsing, USB vendor control writes, and exported symbol usage by other kernel drivers.
- Integration role: abstracts the standard “write external while CPU running, assert reset, write internal, release reset” sequence into a reusable helper instead of each driver reimplementing it.
- Risks: error log strings for internal/external writes appear swapped relative to the actual branch; only FX1 support is active, while FX2 code is compiled out under `#if 0`; callers must know the correct firmware image and when to invoke the helper.
- Study notes: unlike EMI26/EMI62, this helper does not handle FPGA phases or device-specific delays; it is a minimal general-purpose downloader.

## `sources/bpf-next/drivers/usb/misc/idmouse.c`
- Purpose: character-device driver for Siemens/Cherry fingerprint hardware that captures one grayscale image per open and returns it as a PGM stream.
- Important symbols/config: image geometry constants `WIDTH`, `HEIGHT`, `HEADER`, `IMGSIZE`; vendor commands `FTIP_RESET`, `FTIP_ACQUIRE`, `FTIP_RELEASE`, `FTIP_BLINK`; and `struct usb_idmouse`.
- Dependencies: USB bulk reads, vendor control writes, autosuspend, a single bulk-IN endpoint, and a USB minor class (`idmouse%d`).
- Integration role: `open()` powers the interface, runs `idmouse_create_image()`, and stores the finished image in memory; `read()` just serves that buffer to userspace.
- Risks: only one opener is allowed at a time; the driver intentionally overrides the reported packet size with `0x200`, then falls back to the original size on failure; image validity is inferred from hard-coded border-pixel checks, so marginal captures become `-EAGAIN`.
- Study notes: the driver targets an interface class `0x0A`, not a HID path; read semantics are snapshot-based rather than streaming.

## `sources/bpf-next/drivers/usb/misc/iowarrior.c`
- Purpose: full-featured character-device driver for multiple Code Mercenaries IO-Warrior HID-like USB devices, supporting read/write, poll, and ioctls.
- Important symbols/config: the large product ID table, queue constants `MAX_INTERRUPT_BUFFER` and `MAX_WRITES_IN_FLIGHT`, `struct iowarrior`, and UAPI-facing ioctl support through `<linux/usb/iowarrior.h>`.
- Dependencies: interrupt URBs, HID `GET_REPORT`/`SET_REPORT` control requests, wait queues, anchored URBs for async writes, and a custom devnode path under `usb/`.
- Integration role: interface 0 gets de-duplicated input reports, some products use synchronous control-message writes, newer/full-speed variants use async interrupt-out URBs, and `IOW_GETINFO` exposes descriptor-derived metadata to userspace.
- Risks: input queue overflow drops the oldest packet and only signals it via `overflow_flag`; several probe-time USB control/message results are ignored; the driver is single-open and heavily stateful, so unplug/open/write races are managed manually with `present`, `opened`, anchors, and wait queues.
- Study notes: report size is not always the endpoint max packet size; for several products and interface 0 the code overrides it to fixed logical report lengths.

## `sources/bpf-next/drivers/usb/misc/isight_firmware.c`
- Purpose: loads extracted firmware into pre-boot Apple iSight USB cameras so they can disconnect and later reattach as standard UVC-like devices.
- Important symbols/config: only matches `05ac:8300`, expects firmware file `isight.fw`, uses a 50-byte staging buffer, and watches for a record header with `len == 0x8001` as termination.
- Dependencies: generic firmware loader, raw USB vendor control writes to request `0xa0`, and basic buffer parsing logic over the firmware blob.
- Integration role: `probe()` is the loader; it does not keep runtime state and exists purely to push firmware then let the device re-enumerate.
- Risks: `release_firmware(firmware)` is called unconditionally even if `request_firmware()` failed and `firmware` was never initialized in visible code; parsing is custom and trusts the on-disk format; all failures collapse to `-ENODEV`.
- Study notes: the firmware format here is not Intel HEX; each chunk carries its own length and destination request/address header.

## `sources/bpf-next/drivers/usb/misc/ldusb.c`
- Purpose: generic raw interrupt-report driver for LD Didactic USB devices and similar HID-shaped devices that do not use standard HID report definitions.
- Important symbols/config: broad vendor/product table, module parameters `ring_buffer_size`, `write_buffer_size`, `min_interrupt_in_interval`, `min_interrupt_out_interval`, and `struct ld_usb`.
- Dependencies: interrupt URBs for both directions, optional fallback to `HID_REQ_SET_REPORT` over EP0 when no interrupt-out endpoint exists, wait queues, poll, and a USB minor class.
- Integration role: `open()` starts a continuous interrupt-in URB into a report ring buffer, `read()` drains one report at a time, and `write()` sends one buffered interrupt transfer or control-report message.
- Risks: ring-buffer overflow stops resubmission until userspace drains data and the driver manually restarts input; read/write are single-open and can drop bytes when caller buffers are too small; several device behaviors are controlled only by global module parameters, not per-device quirks.
- Study notes: the ring buffer stores `size_t actual_length` followed by raw bytes for each slot, so userspace sees variable-length reports up to the interrupt endpoint size.

## `sources/bpf-next/drivers/usb/misc/legousbtower.c`
- Purpose: character-device driver for the LEGO USB Tower, with packetized interrupt I/O semantics tuned for legacy leJOS/NQC tooling.
- Important symbols/config: module parameters `read_buffer_size`, `write_buffer_size`, `packet_timeout`, `read_timeout`, `interrupt_in_interval`, `interrupt_out_interval`; vendor requests `LEGO_USB_TOWER_REQUEST_RESET` and `LEGO_USB_TOWER_REQUEST_GET_VERSION`; `struct lego_usb_tower`.
- Dependencies: interrupt URBs, vendor control transfers, wait queues, poll, and a USB minor class with custom devnode path.
- Integration role: probe fetches firmware version, open resets the tower and starts the read URB, reads may wait for “packet completion” based on inactivity, and writes submit one interrupt-out URB at a time.
- Risks: packetization is heuristic and delay-based, so latency and framing correctness depend on `packet_timeout`; read-buffer compaction is linear-time per read; disconnect/open state is coordinated manually through `disconnected`, `open_count`, and poisoned URBs.
- Study notes: this driver is closer to a protocol adapter than a raw endpoint bridge, because it deliberately reshapes read timing to satisfy legacy packet expectations.

## `sources/bpf-next/drivers/usb/misc/lvstest.c`
- Purpose: sysfs-driven Link Layer Validation System driver for SuperSpeed root hubs, allowing directed port-state and compliance test operations.
- Important symbols/config: `struct lvs_rh`, sysfs attributes `u3_entry`, `u3_exit`, `hot_reset`, `warm_reset`, `u1_timeout`, `u2_timeout`, `get_dev_desc`, and `enable_compliance`.
- Dependencies: root-hub control requests, hub descriptors/status structures, HCD callbacks (`enable_device`, `free_dev`), PHY notifications, a polling interrupt URB, and workqueue-based deferred status handling.
- Integration role: binds only to a SuperSpeed root hub interface, tracks whether an LVS device is present on a port, exposes sysfs actions that manipulate that port, and synthesizes a temporary `usb_device` object for descriptor/U3 operations that need a child device context.
- Risks: some sysfs operations use `lvs->portnum` without revalidating `present`, so correctness depends on the background root-hub status worker staying current; the fake-device path is specialized and HCD-dependent; sysfs writes can directly alter link state, timeouts, and reset behavior.
- Study notes: `lvs_rh_work()` is central because it clears root-hub change bits, updates `present/portnum`, and notifies the USB PHY about SuperSpeed connect/disconnect events.

## `sources/bpf-next/drivers/usb/misc/onboard_usb_dev.c`
- Purpose: combined platform driver and USB device driver for discrete onboard USB peripherals/hubs that require board-level power, reset, clock, and suspend coordination.
- Important symbols/config: `struct onboard_dev`, regulator/clock/reset sequencing in `onboard_dev_power_on()`/`onboard_dev_power_off()`, sysfs knob `always_powered_in_suspend`, USB5744 SMBus helpers, and the large USB device ID table used by `onboard_dev_usbdev_driver`.
- Dependencies: regulators, optional clock, GPIO reset line, OF matching data from `onboard_usb_dev.h`, USB device-driver registration, role-neutral USB device matching by DT node presence, workqueues, and optional I2C access for Microchip USB5744 hubs.
- Integration role: the platform side owns the physical power domain and a list of currently bound USB child devices; the USB side discovers matching enumerated devices with DT nodes, links them back to the platform device, and adds sysfs cross-links.
- Risks: platform remove must carefully drop the mutex before `device_release_driver()` because USB disconnect paths re-enter list removal; `_find_onboard_dev()` falls back to a `peer-hub` phandle and returns probe deferral if platform probe is racing; suspend power-off decisions depend on walking tracked USB descendants and wakeup state.
- Study notes: this is not a normal function driver for the USB devices themselves; it is board plumbing that keeps onboard peripherals powered and bindable while deferring functional ownership to other USB drivers.

## `sources/bpf-next/drivers/usb/misc/onboard_usb_dev.h`
- Purpose: shared configuration header defining per-compatible power/reset metadata and the OF match table consumed by the onboard USB platform driver.
- Important symbols/config: `MAX_SUPPLIES`, `struct onboard_dev_pdata`, and many `static const` pdata instances such as `microchip_usb5744_data`, `parade_ps5511_data`, `bison_intcamera_data`, and `usb_a_conn_data`.
- Dependencies: OF matching and the platform driver in `onboard_usb_dev.c`.
- Integration role: each `compatible` entry in `onboard_dev_match[]` maps to a small hardware policy bundle: reset pulse width, optional power-on delay, number and names of regulators, and whether the device is treated as a hub.
- Risks: supply count is hard-limited to two here, which constrains future compatibles unless the ABI/header changes; pdata is compile-time/static, so quirks are only expressible through DT compatible selection.
- Study notes: visibility of the `always_powered_in_suspend` sysfs attribute depends on `is_hub`, which is sourced from these pdata entries.

## `sources/bpf-next/drivers/usb/misc/onboard_usb_dev_pdevs.c`
- Purpose: exported helper API for creating and destroying platform devices representing onboard USB devices discovered beneath a parent hub.
- Important symbols/config: `struct pdev_list_entry`, `onboard_dev_create_pdevs()`, `onboard_dev_destroy_pdevs()`, and helper `of_is_onboard_usb_dev()`.
- Dependencies: device tree child-node discovery via `usb_of_get_device_node()`, platform-device creation/destruction, HCD primary/secondary hub distinctions, and the `onboard_dev_match` table from the header.
- Integration role: lets hub-side code create one platform device per supported onboard child, while avoiding duplicates for shared DT nodes, secondary root hubs, and peer-hub topologies.
- Risks: correctness depends on DT topology, especially `peer-hub` links; failure after platform-device creation but before list insertion destroys the platform device immediately, so list ownership is the only lifetime tracking in this file.
- Study notes: the long comment block explains why root-hub and peer-hub cases are special; this file is infrastructure glue, not a device driver by itself.

## `sources/bpf-next/drivers/usb/misc/qcom_eud.c`
- Purpose: Qualcomm EUD driver that toggles emergency USB debug/download hardware and coordinates USB role switching based on EUD events.
- Important symbols/config: register offsets like `EUD_REG_CSR_EUD_EN`, `EUD_REG_SW_ATTACH_DET`, interrupt bits `EUD_INT_VBUS`, `EUD_INT_SAFE_MODE`, `EUD_INT_PET_EUD`, sysfs attribute `enable`, and `struct eud_chip`.
- Dependencies: platform MMIO, a second secure-mode-manager MMIO region written through `qcom_scm_io_writel()`, threaded IRQ handling, and the generic USB role-switch framework.
- Integration role: `enable_store()` turns EUD on/off, the hard IRQ distinguishes VBUS vs safe-mode events, `pet_eud()` re-arms attachment detection, and the threaded IRQ flips the role switch between `USB_ROLE_DEVICE` and `USB_ROLE_HOST`.
- Risks: disabling via sysfs does not visibly clear `chip->enabled`, so `enable_show()` can report stale state after a successful disable; `enable_irq_wake()` return is ignored; `device_init_wakeup()` is only called with `false` in remove, not enabled in probe in the visible code.
- Study notes: the driver mixes ordinary MMIO writes with secure monitor writes, so two protection domains are involved in what looks like a single enable/disable operation.

## `sources/bpf-next/drivers/usb/misc/sisusbvga/Kconfig`
- Purpose: Kconfig entry that gates compilation of the SiS USB VGA dongle driver.
- Important symbols/config: `CONFIG_USB_SISUSBVGA` is a tristate, depends on `(USB_MUSB_HDRC || USB_EHCI_HCD)`, and builds module `sisusbvga`.
- Dependencies: Kbuild/Kconfig only.
- Integration role: exposes the driver to kernel configuration with a short hardware description and an explicit USB 2.0 host-controller requirement.
- Risks: the dependency is specific to certain HCDs, so broader controller compatibility is not expressed here even if the code might work elsewhere.
- Study notes: this file is the user-facing configuration surface for the sisusbvga subtree included below.

## `sources/bpf-next/drivers/usb/misc/sisusbvga/Makefile`
- Purpose: Kbuild rule for the sisusbvga driver.
- Important symbols/config: `obj-$(CONFIG_USB_SISUSBVGA) += sisusbvga.o`.
- Dependencies: `CONFIG_USB_SISUSBVGA`.
- Integration role: compiles the subtree into a single module/object named `sisusbvga.o`.
- Risks: none visible beyond the normal implication that the actual source composition is elsewhere.
- Study notes: useful mainly for confirming the build target name expected by Kconfig help text.

## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb.h`
- Purpose: primary public/internal header for the SiS USB VGA driver, defining transport constants, core device structures, and userspace ioctl ABI.
- Important symbols/config: version macros, buffer sizes `SISUSB_IBUF_SIZE`/`SISUSB_OBUF_SIZE`, endpoint numbers, `struct sisusb_usb_data`, `struct sisusb_packet`, `struct sisusb_info`, `struct sisusb_command`, and ioctl numbers `SISUSB_COMMAND`, `SISUSB_GET_CONFIG_SIZE`, `SISUSB_GET_CONFIG`.
- Dependencies: USB core, krefs, wait queues, mutexes, console support via `<linux/vt_kern.h>`, and table/structure types from `sisusb_struct.h`.
- Integration role: centralizes the driver’s internal state layout and its userspace ABI for register access, mode switching, memory clears, and configuration queries.
- Risks: ioctl and struct layouts are part of a stable ABI surface once exposed; the big-endian conversion macro only covers `struct sisusb_packet`, so callers must separately handle endianness rules for video memory and MMIO as documented in comments.
- Study notes: the comments explicitly distinguish three data-path endianness models: I/O/PCI config are CPU-endian, video memory is raw byte-copy, and MMIO must already be byte-swapped by userspace.

## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb_struct.h`
- Purpose: structure/type definitions for SiS mode tables and the private mode-setting state used by the sisusbvga implementation.
- Important symbols/config: table-entry types `SiS_St`, `SiS_StandTable`, `SiS_Ext`, `SiS_Ext2`, `SiS_CRT1Table`, `SiS_VCLKData`, `SiS_ModeResInfo`, and runtime context `struct SiS_Private`.
- Dependencies: consumed by sisusb mode-setting code and the large static data tables in `sisusb_tables.h`.
- Integration role: provides typed views over register-programming tables, mode metadata, and per-instance register-base pointers used during VGA/CRT programming.
- Risks: these structs encode hardware magic values densely and without runtime validation; layout changes would ripple into every static table entry.
- Study notes: `SiS_Private` is essentially a register-programming context plus pointers into immutable mode tables, so understanding it is key before reading the implementation that applies those tables.

## `sources/bpf-next/drivers/usb/misc/sisusbvga/sisusb_tables.h`
- Purpose: large static data-table blob used by sisusb mode initialization and VGA register programming.
- Important symbols/config: palette tables (`SiS_MDA_DAC`, `SiS_CGA_DAC`, `SiS_EGA_DAC`, `SiS_VGA_DAC`), mode descriptor tables (`SiSUSB_SModeIDTable`, `SiSUSB_EModeIDTable`, `SiSUSB_RefIndex`, `SiSUSB_ModeResInfo`), standard register tables (`SiSUSB_StandTable`, `SiSUSB_CRT1Table`), and clock tables (`SiSUSB_VCLKData`).
- Dependencies: type definitions from `sisusb_struct.h`; SiS resolution identifiers such as `SIS_RI_640x480` are referenced here and must come from other sisusb sources not shown.
- Integration role: this header is the hardware knowledge base for mapping abstract display modes to exact CRT/VCLK/register sequences.
- Risks: the tables are opaque and magic-number heavy, so review/debug work is difficult without datasheets or the applying code; several entries are marked temporary/fake in comments, which signals quirk-driven behavior rather than clean derivation.
- Study notes: because this file is data-only, useful study paths are tracing how a mode ID indexes `SiSUSB_EModeIDTable` and `SiSUSB_RefIndex`, then how the chosen CRT/VCLK tables are written by the implementation.
