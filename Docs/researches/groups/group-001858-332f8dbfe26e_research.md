## `sources/bpf-next/drivers/hid/hid-cp2112.c`
- Purpose / integration: HID driver for the Silicon Labs CP2112 USB-to-SMBus bridge; exposes one `i2c_adapter`, one `gpio_chip` with polled IRQ emulation, and sysfs attributes for PROM-backed USB identity fields.
- Important symbols / dependencies: report ID enums and packed report structs model the device ABI; `struct cp2112_device` holds HID/I2C/GPIO state, shared buffer, waitqueue, and delayed work; main paths are `cp2112_i2c_xfer`, `cp2112_xfer`, `cp2112_raw_event`, `cp2112_probe`; depends on HID raw requests, I2C core, gpiolib/irqchip, sysfs, NLS UTF16 helpers, and USB string descriptor conventions.
- Risks: transfer completion is driven by one waitqueue plus atomic “avail” flags, so the design assumes only one status/read response in flight; I2C support intentionally rejects most multi-message transactions; GPIO IRQs are polling-based rather than hardware-driven; sysfs permission changes are intentionally racy and only advisory.
- Study notes: start with the `cp2112_wait` + `cp2112_raw_event` handshake, then follow how SMBus/I2C requests are serialized into HID reports; the sysfs attribute macros and `chmod_sysfs_attrs()` show how PROM programming state is surfaced to userspace.

## `sources/bpf-next/drivers/hid/hid-creative-sb0540.c`
- Purpose / integration: custom HID driver for the Creative SB0540 receiver that decodes raw 6-byte IR packets into Linux input key events instead of relying on generic HID key mapping.
- Important symbols / dependencies: `creative_sb0540_key_table` and `creative_sb0540_codes` must stay index-aligned; `reverse()` bit-reverses the on-wire code byte; `creative_sb0540_raw_event()` builds the LIRC-style `main_code`; `input_configured` installs the custom keymap and `input_mapping` returns `-1` to bypass generic HID mapping.
- Risks: unknown or reserved codes are logged as errors on every event, so bad traffic can spam logs; decode logic is hard-coded to `len == 6` and the exact packet format.
- Study notes: the file is small but table-driven; the key thing to verify when changing it is that code-table order and key-table order remain identical.

## `sources/bpf-next/drivers/hid/hid-cypress.c`
- Purpose / integration: quirk driver for selected Cypress devices, fixing broken report descriptors and emulating a second mouse wheel mode for one device family.
- Important symbols / dependencies: `CP_RDESC_SWAPPED_MIN_MAX`, `CP_2WHEEL_MOUSE_HACK`, and `VA_INVAL_LOGICAL_BOUNDARY` are stored in `driver_data`; `cp_report_fixup()` dispatches to descriptor patchers, `cp_input_mapped()` adds `REL_HWHEEL`, and `cp_event()` toggles/uses `CP_2WHEEL_MOUSE_HACK_ON`.
- Risks: report fixups depend on simple byte-pattern matches and descriptor sizes; `hid_set_drvdata()` is used as a mutable quirk bitfield rather than a pointer, so later state changes share the same storage.
- Study notes: the most interesting path is the mouse hack: usage `0x00090005` acts like a mode bit, and while it is active, normal `REL_WHEEL` input is mirrored as `REL_HWHEEL`.

## `sources/bpf-next/drivers/hid/hid-debug.c`
- Purpose / integration: HID debug infrastructure backing debugfs `rdesc` and `events` files, plus exported helpers that stringify usages, dump parsed reports, and stream report/input activity.
- Important symbols / dependencies: `hid_usage_table` is the giant usage-name database; exported entry points include `hid_resolv_usage`, `hid_dump_field`, `hid_dump_device`, `hid_dump_report`, `hid_dump_input`, `hid_debug_event`, and the register/init helpers; depends on debugfs, `seq_file`, `kfifo`, waitqueues, spinlocks, krefs, and HID/input naming tables.
- Risks: per-event string formatting allocates memory in atomic contexts and may drop output on allocation failure; unregister/read concurrency is handled defensively and may return `-EIO`; the large static tables make this file size-heavy and maintenance-heavy.
- Study notes: read `hid_resolv_usage()` first, then `hid_debug_events_read()` for the reader/wait model; the split between seq-file output and ring-buffer output explains the many `f == NULL` branches.

## `sources/bpf-next/drivers/hid/hid-dr.c`
- Purpose / integration: DragonRise quirk driver that fixes a broken joystick report descriptor for product `0x0011` and installs custom rumble support for product `0x0006`.
- Important symbols / dependencies: `pid0011_rdesc_fixed` is a full replacement descriptor guarded by `PID0011_RDESC_ORIG_SIZE`; `drff_init()`/`drff_play()` implement memless FF when `CONFIG_DRAGONRISE_FF` is enabled; `dr_input_mapping()` restores older axis mapping behavior for reused HID usages.
- Risks: force-feedback setup assumes the first output report/field has at least seven values and the expected device-specific layout; descriptor replacement only happens when size matches exactly, so firmware variants can bypass the fix.
- Study notes: the long comment describing the original bad descriptor is the key to understanding why the replacement exists; compare it directly with `pid0011_rdesc_fixed`.

## `sources/bpf-next/drivers/hid/hid-elan.c`
- Purpose / integration: custom multitouch driver for selected ELAN touchpads, replacing generic HID input parsing with vendor report decoding and optional mute LED control.
- Important symbols / dependencies: report IDs `0x81/0x82/0x83/0x5d` drive USB/I2C parsing; `elan_get_device_params()` queries max coordinates and resolution via feature reports; `elan_input_configured()` allocates/registers its own MT input device; `elan_start_multitouch()` switches firmware out of mouse emulation; depends on HID raw requests, input MT, LEDs, and USB interface filtering.
- Risks: USB multitouch depends on receiving `ELAN_MT_FIRST_FINGER` followed by `ELAN_MT_SECOND_FINGER`; unexpected ordering drops the gesture; USB devices are accepted only on interface 1; feature-report protocol is fully vendor-specific and fixed-size.
- Study notes: start with `is_not_elan_touchpad()` because many hooks early-exit through it; then read the packet layout comments before the USB/I2C decode helpers.

## `sources/bpf-next/drivers/hid/hid-elecom.c`
- Purpose / integration: descriptor-fixup-only driver for Elecom mice/trackballs whose reported button counts or wheel descriptors are wrong for Linux.
- Important symbols / dependencies: `mouse_button_fixup()` patches report descriptor bytes in place after validating expected marker bytes; `elecom_report_fixup()` selects product-specific offsets and replacement button counts, plus one BM084 horizontal-wheel fix.
- Risks: every fix is offset-based and tied to a specific descriptor shape; new firmware revisions can silently miss the fix or, if guards were weakened, patch the wrong bytes.
- Study notes: this file is mostly a catalog of product-specific descriptor layouts; the offset comments are the real maintenance documentation.

## `sources/bpf-next/drivers/hid/hid-elo.c`
- Purpose / integration: HID touchscreen driver for Elo USB 4000/4500 devices, with a firmware workaround that periodically sends SmartSet diagnostics to keep some broken units behaving.
- Important symbols / dependencies: `elo_input_configured()` remaps the device from mouse-style `BTN_LEFT` to touchscreen-style `BTN_TOUCH`; `elo_raw_event()` consumes `'T'` packets and forwards them to `elo_process_data()`; `elo_work()` and SmartSet helpers use USB vendor control transfers; depends on HID input, USB core, delayed work, and a global workqueue.
- Risks: the workaround is heuristic and keyed off `bcdDevice == 0x010d` plus sibling USB IDs; the delayed work requeues indefinitely until removal; unknown reports are only logged and passed through.
- Study notes: the pressure path is subtle: pressure is only populated when `data[1] & 0x80`, while touch press/release comes from separate status bits.

## `sources/bpf-next/drivers/hid/hid-emsff.c`
- Purpose / integration: memless rumble support for the EMS Trio Linker Plus II by taking over force-feedback handling from generic HID FF.
- Important symbols / dependencies: `emsff_init()` finds the first HID output report, checks field/value capacity, seeds an initial report, and registers `FF_RUMBLE`; `emsff_play()` scales 16-bit weak/strong magnitudes down to device bytes and submits a `HID_REQ_SET_REPORT`.
- Risks: like other small FF HID drivers, it hard-codes the output report layout and assumes the first output report is the correct one; no device-specific fallback exists if firmware layout differs.
- Study notes: compare this with `hid-dr.c`; the structure is almost the same, but the report byte protocol is simpler and always uses bytes 1 and 2 for weak/strong intensity.

## `sources/bpf-next/drivers/hid/hid-evision.c`
- Purpose / integration: small quirk driver for EVision devices that filters bogus consumer usages from one keyboard model and widens a TeLink receiver descriptor’s usage maximum.
- Important symbols / dependencies: `evision_input_mapping()` ignores specific consumer “configuration/reset” usages only for `USB_DEVICE_ID_EVISION_ICL01`; `evision_report_fixup()` patches a descriptor of size `236` at `USAGE_MAX_INDEX` from usage max `3` to `5`.
- Risks: both behaviors are highly pattern-specific and assume exact usage encodings or descriptor layout; if traffic changes, the filter may become too narrow or too broad.
- Study notes: the point here is suppression, not translation; almost all behavior is still expected to come from the generic HID stack.

## `sources/bpf-next/drivers/hid/hid-ezkey.c`
- Purpose / integration: quirk driver for a BTC/ezkey keyboard with nonstandard consumer usages implementing mouse button and wheel behavior.
- Important symbols / dependencies: `ez_input_mapping()` remaps consumer usages `0x230`, `0x231`, and `0x232` to `BTN_MOUSE`, `REL_WHEEL`, and a temporary `REL_HWHEEL`; `ez_event()` intercepts that temporary horizontal-wheel event and re-emits it as inverted vertical wheel motion.
- Risks: the translation assumes the device’s bogus wheel usage is never intended to be a real horizontal wheel; only the explicitly listed usages are handled.
- Study notes: the two-phase mapping is deliberate: generic HID mapping gives the event a slot, then the event hook corrects the semantic meaning before it reaches userspace.
