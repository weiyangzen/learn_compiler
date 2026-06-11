## `sources/bpf-next/drivers/hid/hid-thrustmaster.c`
Purpose: HID-side bootstrap driver for certain Thrustmaster wheels that initially enumerate as a generic FFB wheel; it identifies the real wheel model over USB control transfer and sends a wheel-specific mode-switch request to unlock full functionality.

Important symbols/configuration: `tm_wheel_info` and `tm_wheels_infos[]` map model IDs to switch values and names; `tm_wheel_response` models the vendor response to request `73`; `model_request` and `change_request` are the two control requests; `thrustmaster_interrupts()` sends a hardcoded interrupt sequence (`setup_arr`) to avoid a T300RS init crash; probe disables generic HID FF via `HID_CONNECT_DEFAULT & ~HID_CONNECT_FF`.

Dependencies/integration: uses HID core plus raw USB control/interrupt APIs (`usb_fill_control_urb`, `usb_interrupt_msg`, `usb_submit_urb`). The driver binds only `0x044f:0xb65d` and relies on async URB callbacks (`thrustmaster_model_handler`, `thrustmaster_change_handler`) to finish init.

Risks: behavior is heavily reverse-engineered and partially speculative; matching uses a fixed `tm_wheels_infos_length` instead of `ARRAY_SIZE`; one URB is reused for both model query and mode switch; comments note protocol violations and unsupported TMX multi-packet switching. Study notes: this is a good example of a HID driver that primarily exists to perform vendor USB bring-up rather than steady-state input handling.

## `sources/bpf-next/drivers/hid/hid-tivo.c`
Purpose: remaps a few nonstandard vendor and consumer usages for TiVo Slide remotes to Linux keycodes that better match user expectations.

Important symbols/configuration: `HID_UP_TIVOVENDOR` defines the private usage page; `tivo_input_mapping()` overrides mappings for TiVo, Live TV, thumbs up/down, Enter, and Info; returns `1` only for handled usages so generic HID mapping still covers the rest.

Dependencies/integration: very small HID input-mapping-only driver; depends on `hid-ids.h` for TiVo device IDs and uses `module_hid_driver()` with no custom probe/remove path.

Risks: mapping table is intentionally narrow and usage-specific; unsupported vendor usages silently fall back to generic HID behavior. Study notes: useful reference for how `input_mapping` can surgically replace default key translation without touching transport or report parsing.

## `sources/bpf-next/drivers/hid/hid-tmff.c`
Purpose: adds force-feedback support for older ThrustMaster HID devices by locating a suitable HID output field and wiring it to Linux FF effect playback.

Important symbols/configuration: `tmff_device` holds the chosen output `report` and `ff_field`; `tmff_scale_u16()` and `tmff_scale_s8()` rescale Linux FF magnitudes into device logical ranges; `tmff_play()` handles `FF_CONSTANT` and `FF_RUMBLE`; `tmff_init()` scans output reports for usage `THRUSTMASTER_USAGE_FF`; compiled behavior depends on `CONFIG_THRUSTMASTER_FF`.

Dependencies/integration: built on HID output reports plus input force-feedback core (`input_ff_create_memless`, `hid_hw_request`). Device table uses `driver_data` to select supported effect bits (`ff_rumble` vs `ff_joystick`).

Risks: assumes the first matching output field is the FF actuator field; ignores duplicate or cross-report FF fields; no explicit cleanup path for allocated `tmff_device` after successful registration is visible here, so lifetime relies on memless FF/input teardown patterns elsewhere. Study notes: good example of legacy HID FF integration where report structure is inferred from usages rather than device-specific packets.

## `sources/bpf-next/drivers/hid/hid-topre.c`
Purpose: fixes broken report descriptors on Topre REALFORCE keyboards whose non-boot interface declares array input but actually emits variable events.

Important symbols/configuration: `topre_report_fixup()` pattern-matches two descriptor layouts by size and byte offsets, then changes the `Input` flags byte from `0x00` to `0x02` to mark variable input.

Dependencies/integration: pure report-fixup driver; no custom probe path. Device table covers a few REALFORCE R2/R3 models via `hid-ids.h`.

Risks: byte-offset fixups are brittle and tied to known descriptor revisions; if firmware changes without size/offset stability, fixup may silently not apply. Study notes: this is a minimal descriptor patcher, useful for understanding how HID drivers can correct device-declared semantics without rewriting full descriptors.

## `sources/bpf-next/drivers/hid/hid-topseed.c`
Purpose: remaps vendor-page usages on TopSeed/BTC/Chicony remote-control devices to Linux multimedia/color/application keys.

Important symbols/configuration: `ts_input_mapping()` only handles `HID_UP_LOGIVENDOR` usages and maps a fixed set to keys like `KEY_WLAN`, `KEY_MEDIA`, `KEY_RED`, `KEY_BLUE`, etc.; unhandled usages return `0` for fallback mapping.

Dependencies/integration: HID input-mapping-only driver with a broad device table spanning several rebadged remotes.

Risks: only vendor-page codes are customized, so any generic-page oddities are out of scope; sharing a single mapping across several brands assumes identical vendor usage semantics. Study notes: another compact mapping driver, but broader and more vendor-reuse-oriented than `hid-tivo.c`.

## `sources/bpf-next/drivers/hid/hid-twinhan.c`
Purpose: translates TwinHan IR remote keyboard-page usages into meaningful remote-control keycodes and suppresses synthetic modifier bytes used to encode combo buttons.

Important symbols/configuration: `twinhan_input_mapping()` accepts only `HID_UP_KEYBOARD`; maps many usage IDs to remote keys (`KEY_EPG`, `KEY_RECORD`, `KEY_CHANNELUP`, etc.); returns `-1` for extra modifier usages `0x0e0..0x0e7` so they are discarded.

Dependencies/integration: input-mapping-only HID driver for a single TwinHan device ID.

Risks: combo-button handling is hardcoded around observed encodings for power/volume; returning `-1` to kill usages is deliberate but can hide future legitimate modifier data on variant hardware. Study notes: helpful example where a HID keyboard-like device is repurposed into a remote by remapping and selectively dropping raw keys.

## `sources/bpf-next/drivers/hid/hid-u2fzero.c`
Purpose: exposes U2F Zero / NitroKey U2F vendor HID functions as a pluggable LED blink interface and a hardware RNG source.

Important symbols/configuration: `hw_configs[]` abstracts per-revision command bytes; `u2f_hid_msg`/`u2f_hid_report` model the 64-byte U2F HID framing; `u2fzero_send()` sends wink commands; `u2fzero_recv()` submits an interrupt URB, issues an output report, and waits for completion; `u2fzero_brightness_set()` maps any nonzero brightness to wink; `u2fzero_rng_read()` issues an RNG command and copies safe payload length.

Dependencies/integration: mixes HID, `hidraw`, LEDs, `hwrng`, and raw USB URB plumbing. Probe starts with `HID_CONNECT_HIDRAW`, derives the hidraw minor for user-visible LED/RNG names, and reuses usbhid URB metadata to construct its own interrupt URB.

Risks: `u2fzero_fill_in_urb()` return value is ignored in probe, so LED/RNG setup can proceed even if URB allocation/fill failed; buffer sizing/report-size interaction is subtle (`hid_hw_output_report` uses `sizeof(struct u2f_hid_msg)` while the outbound buffer stores `struct u2f_hid_report`); transport is serialized by a mutex but read timeout/error paths only return zero bytes to hwrng callers. Study notes: strong example of a HID driver exporting non-input kernel subsystems.

## `sources/bpf-next/drivers/hid/hid-uclogic-core-test.c`
Purpose: KUnit coverage for `uclogic_exec_event_hook()` matching and scheduling behavior.

Important symbols/configuration: `hook_events[]` seeds two hook signatures; `test_events[]` exercises exact-match, wrong-size, and wrong-order cases; `fake_work()` is a no-op work item used to initialize hooks; test populates `p.event_hooks` manually and verifies the boolean result only.

Dependencies/integration: directly includes `hid-uclogic-params.h` and depends on the core implementation being compiled into the same TU when `CONFIG_HID_KUNIT_TEST` is enabled.

Risks: test does not assert that `schedule_work()` actually ran, only that matching returned true/false; list setup mirrors internal assumptions about hook ownership and layout. Study notes: useful for understanding expected event-hook matching semantics: exact size plus exact bytewise equality.

## `sources/bpf-next/drivers/hid/hid-uclogic-core.c`
Purpose: main runtime driver for UC-Logic-derived tablets, combining parameter discovery, report-descriptor replacement, raw report rewriting, input remapping, and resume reinitialization.

Important symbols/configuration: `uclogic_inrange_timeout()` synthesizes pen-out-of-range events for hardware that never sends them; `uclogic_report_fixup()` swaps in a generated descriptor from `drvdata`; `uclogic_input_mapping()` remaps oversized keypad button ranges and can suppress invalid pen usages; `uclogic_input_configured()` names sub-devices and disables `EV_MSC` on touch-ring inputs; `uclogic_raw_event()` dispatches to `uclogic_exec_event_hook()`, `uclogic_raw_event_pen()`, and `uclogic_raw_event_frame()` to rewrite incoming bytes in place.

Dependencies/integration: centered on `struct uclogic_params` produced by `hid-uclogic-params.c`; depends on `usbhid` and timer/work infrastructure; forces `HID_QUIRK_MULTI_INPUT` and `HID_QUIRK_HIDINPUT_FORCE` so userspace sees separate pad/pen nodes.

Risks: much behavior depends on byte offsets and device-specific descriptor synthesis; raw event rewriting mutates reports in place and relies on accurate report IDs/subreport tables; reconnect/event-hook logic is asynchronous; duplicate `MODULE_DESCRIPTION` appears at file end. Study notes: this is the execution half of the UC-Logic stack; read it together with `hid-uclogic-params.*` and `hid-uclogic-rdesc.*`.

## `sources/bpf-next/drivers/hid/hid-uclogic-params-test.c`
Purpose: KUnit tests for UGEE v2 descriptor parsing and event-hook cleanup idempotence.

Important symbols/configuration: parameterized `uclogic_parse_ugee_v2_desc_cases[]` covers invalid input, zero resolution, and frame-type variants (`BUTTONS`, `DIAL`, `MOUSE`); `hid_test_uclogic_params_cleanup_event_hooks()` calls `uclogic_params_ugee_v2_init_event_hooks()` then repeatedly invokes cleanup to ensure `p.event_hooks` becomes and stays `NULL`.

Dependencies/integration: directly includes both `hid-uclogic-params.h` and `hid-uclogic-rdesc.h`; fabricates a minimal `hid_device` plus `fake_device` to satisfy `hid_get_drvdata()` access used by battery quirk logic.

Risks: parsing assertions focus on selected placeholder values rather than full descriptor semantics; cleanup test only checks pointer nulling, not work cancellation side effects. Study notes: these tests document the raw string-descriptor layout expected from UGEE v2 tablets.

## `sources/bpf-next/drivers/hid/hid-uclogic-params.c`
Purpose: parameter-discovery engine for UC-Logic/Huion/UGEE/XP-Pen tablets. It probes device-specific USB string descriptors and interface topology, generates replacement report descriptors, and populates `uclogic_params` with per-interface rewrite rules.

Important symbols/configuration: core helpers include `uclogic_params_get_str_desc()`, `uclogic_params_pen_init_v1()/v2()`, `uclogic_params_frame_init_with_desc()`, `uclogic_params_get_desc()`, and cleanup functions; major device-family initializers are `uclogic_params_huion_init()`, `uclogic_params_ugee_v2_init()`, and `uclogic_params_init_ugee_xppen_pro()`; `uclogic_probe_interface()` sends magic interrupt data to enable full-function mode; `uclogic_params_parse_ugee_v2_desc()` extracts X/Y/pressure/button metadata from a vendor string descriptor.

Dependencies/integration: tightly coupled to `hid-uclogic-rdesc.*` templates and constants, plus `hid-uclogic-core.c` consumers of `struct uclogic_params`; uses USB string/control APIs, workqueues, and device/vendor/product/interface branching.

Risks: large amount of reverse-engineered protocol knowledge, magic descriptor indexes (`100`, `123`, `200`, `201`), and exact-length checks; many families are distinguished by VID/PID plus interface number, so firmware/interface changes can invalidate probing; some paths mark interfaces invalid rather than preserving generic behavior. Study notes: this is the key file for model support expansion; trace from `uclogic_params_init()` switch cases into family-specific probe paths.

## `sources/bpf-next/drivers/hid/hid-uclogic-params.h`
Purpose: shared ABI/header for UC-Logic parameter discovery and raw-event rewriting state.

Important symbols/configuration: quirk bits `UCLOGIC_MOUSE_FRAME_QUIRK` and `UCLOGIC_BATTERY_QUIRK`; enums for pen in-range mode and frame type; declarative structs `uclogic_params_pen`, `uclogic_params_frame`, `uclogic_raw_event_hook`, `uclogic_params`, and `uclogic_drvdata`; exported APIs `uclogic_params_init()`, `uclogic_params_get_desc()`, `uclogic_params_cleanup()`, `uclogic_params_hid_dbg()`.

Dependencies/integration: consumed by both the runtime core and KUnit tests; embeds Linux HID, USB, list, timer/input-facing metadata via `uclogic_drvdata`.

Risks: semantics depend heavily on comments, especially which fields are valid only when IDs/non-NULL pointers are present; `frame_list[3]` and `subreport_list[3]` cap extensibility unless struct definitions change. Study notes: read the comments closely; they define the contract between probe-time parameter synthesis and runtime event transformation.

## `sources/bpf-next/drivers/hid/hid-uclogic-rdesc-test.c`
Purpose: KUnit tests for the placeholder-substitution engine that materializes HID report descriptors from templates.

Important symbols/configuration: parameterized `uclogic_template_cases[]` covers empty/small/no-placeholder templates, end-of-buffer placeholder truncation, pen placeholders, and frame-button placeholders; test calls `uclogic_rdesc_template_apply()` and compares output bytes against expected arrays.

Dependencies/integration: imports the KUnit-visible symbol from `hid-uclogic-rdesc.c` via `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`.

Risks: validates byte substitution behavior only, not whether resulting descriptors are semantically acceptable to HID core. Study notes: strongest documentation of placeholder encoding: pen placeholders expand to little-endian u32 payloads, frame button placeholders become `Usage Maximum` short items.

## `sources/bpf-next/drivers/hid/hid-uclogic-rdesc.c`
Purpose: repository of fixed and templated HID report descriptors for many UC-Logic-family devices, plus the template application routine.

Important symbols/configuration: many `uclogic_rdesc_*_arr` blobs replace broken original descriptors; template families include `uclogic_rdesc_v1_pen_template_arr`, `uclogic_rdesc_v2_pen_template_arr`, UGEE v2 pen/frame/battery templates, and XP-Pen Pro variants; `uclogic_ugee_v2_probe_arr` contains the magic interrupt payload used during bring-up; `uclogic_rdesc_template_apply()` walks a copied template buffer and replaces `UCLOGIC_RDESC_PEN_PH_HEAD` or `UCLOGIC_RDESC_FRAME_PH_BTN_HEAD` markers with numeric parameters.

Dependencies/integration: all descriptor-generation logic in `hid-uclogic-params.c` depends on these arrays and sizes; exported under `EXPORT_SYMBOL_IF_KUNIT` for tests.

Risks: descriptor blobs are static protocol artifacts with little runtime validation; template substitution writes 32-bit values directly over marker bytes, so template construction must keep placeholder widths exact; many descriptors are specialized by observed hardware behavior and can drift from firmware reality. Study notes: this file is the device ABI catalog for UC-Logic support.

## `sources/bpf-next/drivers/hid/hid-uclogic-rdesc.h`
Purpose: public declarations for the UC-Logic descriptor catalog and template constants.

Important symbols/configuration: original descriptor size constants used for guarded replacement; placeholder macros and enum `uclogic_rdesc_ph_id`; virtual report IDs for pen/frame/touch/dial/battery; extern declarations for all fixed/template descriptor arrays and the probe payload; constants like `UCLOGIC_RDESC_UGEE_G5_FRAME_RE_LSB` expose byte/bit offsets later consumed by runtime rewriting.

Dependencies/integration: consumed by `hid-uclogic-params.c`, tests, and indirectly by `hid-uclogic-core.c` through populated params.

Risks: acts as a cross-file protocol contract, so stale sizes/IDs would break both probing and raw-event transforms. Study notes: this header is the quickest map of supported descriptor families and placeholder semantics.

## `sources/bpf-next/drivers/hid/hid-udraw-ps3.c`
Purpose: custom multi-input driver for the THQ PS3 uDraw tablet, splitting one HID stream into separate joypad, touchpad, pen, and accelerometer input devices.

Important symbols/configuration: `struct udraw` stores four `input_dev`s plus state for unreliable two-finger tracking; `udraw_raw_event()` decodes a fixed 27-byte packet into joypad buttons/D-pad, pen/touch coordinates, pen pressure, and accel axes; helper setup functions configure each synthetic input device with axis/key ranges and properties; probe allocates/registers the devices, then starts HID with `HID_CONNECT_HIDRAW | HID_CONNECT_DRIVER`.

Dependencies/integration: bypasses generic HID input mapping almost entirely by reporting directly to `input_dev`s from `raw_event`; open/close handlers bridge each synthetic input node to `hid_hw_open/close`.

Risks: packet layout is entirely hardcoded; `clamp_accel()` arithmetic appears suspicious because it divides by `(range * 0xFF)`, likely collapsing values heavily; `ret = input_register_device(...) || ...` converts failures to boolean `1` rather than the real errno. Study notes: good case study in building multiple higher-level Linux input devices from one opaque vendor HID stream.

## `sources/bpf-next/drivers/hid/hid-universal-pidff.c`
Purpose: generic wrapper for USB PID force-feedback devices, adding manual button mapping, FF initialization via `hid-pidff`, and minor axis tuning quirks.

Important symbols/configuration: `universal_pidff_input_mapping()` extends joystick button mapping past the default range by mapping overflow into later keycodes or `KEY_RESERVED`; `universal_pidff_probe()` starts HID without generic FF, verifies presence of a PID usage-page collection, and calls `hid_pidff_init_with_quirks()` with `id->driver_data`; `universal_pidff_input_configured()` reduces fuzz/deadzone on detected absolute axes and applies a special FFBeast `ABS_Y` override.

Dependencies/integration: depends on `usbhid/hid-pidff.h` and quirk flags like `HID_PIDFF_QUIRK_FIX_CONDITIONAL_DIRECTION`; device table is extensive and model-specific.

Risks: some variable declarations appear after early statements inside a function body, which is fine in modern kernel C but easy to overlook when reading older style; overflowing buttons are deliberately degraded to generic keys/`KEY_RESERVED`, preserving scans but not ideal semantics; devices without PID collections exit successfully, which can hide misdetection. Study notes: this is an adapter layer around generic PID FF, not a packet-level implementation.

## `sources/bpf-next/drivers/hid/hid-viewsonic.c`
Purpose: replaces the broken report descriptor of the ViewSonic/Signotec PD1011 signature pad with a fixed stylus descriptor.

Important symbols/configuration: `PD1011_RDESC_ORIG_SIZE` gates replacement; `pd1011_rdesc_fixed[]` defines corrected X/Y ranges, in-range/tip bits, and pressure field; `viewsonic_report_fixup()` swaps the descriptor only for matching product IDs and exact original size.

Dependencies/integration: pure report-fixup HID driver bound to two vendor/product combinations representing the same hardware.

Risks: exact-size matching means descriptor revisions outside the known 408-byte original are left untouched; full fixed descriptor must stay aligned with actual report packet format. Study notes: similar pattern to `hid-topre.c`, but uses whole-descriptor replacement instead of byte patching.

## `sources/bpf-next/drivers/hid/hid-vivaldi-common.c`
Purpose: shared helpers for ChromeOS Vivaldi keyboards that expose function-row physical keymaps through HID feature reports and sysfs.

Important symbols/configuration: `vivaldi_feature_mapping()` looks for Google vendor feature usage `HID_USAGE_FN_ROW_PHYSMAP`, fetches the feature report with `hid_hw_raw_request()`, feeds it back through `hid_report_raw_event()`, and stores the selected physical mapping in `struct vivaldi_data`; sysfs support is provided by `function_row_physmap_show`, `vivaldi_is_visible()`, and exported `vivaldi_attribute_groups[]`.

Dependencies/integration: expects driver data at `hdev` to begin with `struct vivaldi_data` from `<linux/input/vivaldi-fmap.h>`; exported helpers are consumed by `hid-vivaldi.c` and potentially other Vivaldi-group drivers.

Risks: assumes only ordinal usages within `[1, VIVALDI_MAX_FUNCTION_ROW_KEYS]` matter; relies on subtle buffer handling for unnumbered reports because `hid_hw_raw_request()` prepends report ID 0. Study notes: this file is the feature/sysfs plumbing, not the device-binding layer.

## `sources/bpf-next/drivers/hid/hid-vivaldi-common.h`
Purpose: small shared header declaring the Vivaldi helper entry points.

Important symbols/configuration: prototypes for `vivaldi_feature_mapping()` and exported `vivaldi_attribute_groups[]`.

Dependencies/integration: used by `hid-vivaldi.c`; intentionally opaque, keeping implementation details in the common C file.

Risks: minimal; the main contract is that callers must supply compatible driver data layout. Study notes: thin façade over the common helper module.

## `sources/bpf-next/drivers/hid/hid-vivaldi.c`
Purpose: generic binder for devices in HID group `HID_GROUP_VIVALDI`, allocating `struct vivaldi_data`, starting HID, and wiring in the shared feature-mapping/sysfs helpers.

Important symbols/configuration: `vivaldi_probe()` allocates `struct vivaldi_data`, stores it as driver data, parses HID, and starts hardware; driver table matches any bus/vendor/product within the Vivaldi HID group; `feature_mapping = vivaldi_feature_mapping` and `.driver.dev_groups = vivaldi_attribute_groups` attach the shared behavior.

Dependencies/integration: depends almost entirely on `hid-vivaldi-common.*` and `<linux/input/vivaldi-fmap.h>` definitions.

Risks: no device-specific quirks here, so any model-specific issues must be solved by grouping or by other Vivaldi drivers. Study notes: this is the thin integration layer that makes the common helper active.

## `sources/bpf-next/drivers/hid/hid-vrc2.c`
Purpose: fixes the report descriptor of the VRC-2 car controller and ignores a bogus secondary interface.

Important symbols/configuration: local VID/PID definitions avoid polluting `hid-ids.h`; `vrc2_rdesc_fixed[]` defines a simple 2-axis joystick descriptor; `vrc2_report_fixup()` always swaps to that descriptor and logs it; `vrc2_probe()` rejects interfaces with original descriptor size `23`, then does normal parse/start.

Dependencies/integration: report-fixup driver with a custom probe guard for dual-endpoint hardware behavior.

Risks: fixup is unconditional for accepted interfaces, so it assumes all non-bogus endpoints on this VID/PID share the same packet format; secondary-interface detection via `dev_rsize == 23` is heuristic. Study notes: useful example of local VID/PID scoping plus interface filtering before HID startup.
