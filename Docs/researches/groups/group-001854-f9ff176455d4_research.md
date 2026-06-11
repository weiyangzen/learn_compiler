## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__Artist24.bpf.c`
- Purpose: HID-BPF fixup for XP-Pen Artist 24 / Artist 24 Pro stylus interfaces. It rewrites the report descriptor and filters bad pen-event sequences caused by firmware misusing the eraser bit.
- Important symbols/configuration: `VID_UGEE`, `PID_ARTIST_24`, `PID_ARTIST_24_PRO`, `HID_BPF_CONFIG(...)`, `fixed_rdesc[]`, state-bit macros (`TIP_SWITCH`, `BARREL_SWITCH`, `ERASER`, `IN_RANGE`), `prev_state`, `hid_fix_rdesc_xppen_artist24`, `xppen_24_fix_eraser`, `probe`.
- Dependencies: relies on `hid_bpf_get_data()`, `HID_BPF_RDESC_FIXUP`, `HID_BPF_DEVICE_EVENT`, `HID_BPF_OPS`, `HID_IGNORE_EVENT`, `BIT()`, and BPF section macros from the shared headers.
- Integration role: `hid_rdesc_fixup` replaces the descriptor so userspace sees `Secondary Barrel Switch` instead of `Eraser`; `hid_device_event` suppresses false out-of-proximity and impossible tip+eraser transitions; `probe` gates attachment to 107-byte descriptors whose byte 17 is still the original eraser usage.
- Risks: `prev_state` is a single static byte, so state tracking is not visibly scoped per device/report stream in this file; descriptor replacement is hardcoded and offset-sensitive; the event filter assumes 10-byte reports and specific firmware behavior.
- Study notes: the key behavioral rule is “ignore bogus releases while the tip was previously down” and “ignore simultaneous `TIP_SWITCH|ERASER` changes,” because those are treated as firmware-emulated eraser transitions rather than real pen state changes.

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__ArtistPro16Gen2.bpf.c`
- Purpose: HID-BPF corrections for Artist Pro Gen2 14/16/19 devices. It fixes descriptor semantics, remaps a bogus eraser/tip combination, and compensates coordinate drift caused by pen tilt.
- Important symbols/configuration: product IDs `0x095A/0x095B/0x096A`, `fixed_rdesc[]`, `hid_fix_rdesc_xppen_artistpro16gen2`, `xppen_16_fix_eraser`, `compensate_coordinates_by_tilt`, `xppen_16_fix_angle_offset`, per-size offset tables `angle_offsets_{horizontal,vertical}_{14,16,19}`, and `probe`.
- Dependencies: same HID-BPF helper stack as the Artist24 program, plus heavy use of raw descriptor byte offsets and `hctx->hid->product` for per-model branching.
- Integration role: descriptor fixup changes the button layout to expose `Secondary Barrel Switch`, `Invert`, and `Eraser` correctly, then patches physical dimensions for 14-inch and 19-inch variants by editing descriptor bytes in place; device-event processing first adjusts X/Y coordinates from tilt, then converts `Tip Switch + Invert + InRange` into eraser-only state.
- Risks: tilt compensation is table-driven and fully hardcoded, so correctness depends on the empirical tables staying aligned with firmware coordinate scaling; descriptor edits use fixed offsets (`62/63`, `72/73`, `17`) and exact descriptor size `113`; the `-128` tilt case is explicitly skipped because absolute angle would exceed the 0..127 tables.
- Study notes: this file is more than a semantic remap; it is also a calibration layer. The compensation math is simple saturation arithmetic around a precomputed `sin(angle) * height` model, making it easier for the verifier than runtime trig.

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__Deco01V3.bpf.c`
- Purpose: HID-BPF fixup for Deco 01 V3. It turns the pad’s keyboard-like report stream into a tablet-pad button bitmap and patches the pen descriptor’s incorrect tilt logical range.
- Important symbols/configuration: `PAD_REPORT_DESCRIPTOR_LENGTH`, `PEN_REPORT_DESCRIPTOR_LENGTH`, `PAD_REPORT_LENGTH`, `PAD_REPORT_ID`, `PAD_NUM_BUTTONS`, `fixed_rdesc_pad[]`, `wrong_logical_range`, `correct_logical_range`, `pad_buttons[]`, `xppen_deco01v3_rdesc_fixup`, `xppen_deco01v3_device_event`.
- Dependencies: uses `hid_report_helpers.h` descriptor-construction macros for the replacement pad descriptor, plus generic HID-BPF helpers and `BIT()`.
- Integration role: `hid_rdesc_fixup` branches on descriptor size. For the pad descriptor (`102` bytes), it replaces the whole descriptor with a tablet-function-keys layout. For the pen descriptor (`109` bytes), it conditionally patches the two tilt-range byte sequences in place. `hid_device_event` rewrites report ID `6` from scattered keyboard codes into `{report_id, button_mask, ...}`.
- Risks: pen fixes depend on exact byte offsets `89` and `101` and only apply if the local 4-byte pattern matches; the pad mapping depends on stable firmware keycodes and special-cases button 3 from `data[1] & BIT(2)`; vendor-specific descriptors are intentionally untouched.
- Study notes: the pad rewrite keeps dummy tablet-related fields so the device is classified as a tablet pad, not just a generic keypad. The event logic is purely translational and stateless.

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__Deco02.bpf.c`
- Purpose: HID-BPF rewrite for Deco 02’s main 188-byte descriptor so the exposed keyboard/dial interface becomes a proper tablet-pad report while preserving pen functionality.
- Important symbols/configuration: `RDESC_SIZE_PAD`, `REPORT_SIZE_PAD`, `REPORT_ID_BUTTONS`, `PAD_BUTTON_COUNT`, `RDESC_KEYBOARD_OFFSET`, `fixed_rdesc_pad[]`, `xppen_deco02_rdesc_fixup`, `xppen_deco02_device_event`, `probe`.
- Dependencies: depends on `hid_report_helpers.h` macros such as `Usage_*`, `Collection*`, and `FixedSizeVendorReport(...)`, plus the shared HID-BPF helper layer.
- Integration role: the replacement descriptor embeds a copy of the original pen report, then appends a new keypad/tablet-function-keys application collection where byte 1 becomes a relative dial and byte 2 becomes a six-button bitmask. The device-event hook rewrites incoming report ID `3` keyboard events into that new format.
- Risks: the event mapping assumes the original key/dial codes are stable and only scans bytes `2..7`; `dial_code` is stored in `__u8` even though `-1` is used semantically for counterclockwise motion; the odd `BIT(05)` spelling is valid C but easy to misread; `RDESC_KEYBOARD_OFFSET` is defined but unused in the visible code.
- Study notes: this file explicitly sacrifices modifier-byte fidelity by reusing byte 1 for the wheel. That is acceptable here because the comments argue the original keyboard encoding is already lossy and abnormal for combo presses.

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__DecoMini4.bpf.c`
- Purpose: HID-BPF support for Deco Mini 4 in compatibility mode. It replaces both pad and pen descriptors and remaps pad button reports from keyboard codes into a button bitmap.
- Important symbols/configuration: `RDESC_SIZE_PAD`, `RDESC_SIZE_PEN`, `PAD_REPORT_ID`, the descriptor-value macros `LOGICAL_MAX_X/Y`, `PHYSICAL_MAX_X/Y`, `PRESSURE_MAX`, `pad_buttons[]`, `fixed_pad_rdesc[]`, `fixed_pen_rdesc[]`, `hid_rdesc_fixup_xppen_deco_mini_4`, `hid_device_event_xppen_deco_mini_4`, `probe`.
- Dependencies: uses shared HID-BPF helpers and raw byte descriptors rather than the descriptor-builder DSL.
- Integration role: `probe` accepts either the pad (`177`) or pen (`109`) descriptor for the compatibility-mode interfaces. `hid_rdesc_fixup` swaps in fully rewritten descriptors, and `hid_device_event` normalizes report ID `0x06` into `{id, button_mask, ...}` using the same keycode model as Deco01V3.
- Risks: both descriptors are handwritten byte arrays, so layout mistakes are harder to audit than the macro-based descriptors elsewhere; only compatibility mode is supported even though the comments note a raw mode on a third interface; button 3 remains a bit test in `data[1]`, so the mapping is firmware-format-specific.
- Study notes: the descriptor constants are derived from a 12-byte device-supplied capability blob. The pen descriptor compresses pressure into a 13-bit field followed by 19 bits of padding, which is the kind of layout detail worth checking if debugging userspace parsing.

## `sources/bpf-next/drivers/hid/bpf/progs/hid_bpf.h`
- Purpose: tiny shared ABI header for HID-BPF programs.
- Important symbols/configuration: section-name macros `HID_BPF_DEVICE_EVENT` and `HID_BPF_RDESC_FIXUP`, `HID_BPF_OPS(name)` for `.struct_ops.link`, `hid_set_name(...)`, and `struct hid_bpf_probe_args`.
- Dependencies: this file is intentionally minimal and is consumed by device-specific programs plus helper headers.
- Integration role: it standardizes how programs expose struct-ops hooks and how `probe` programs receive descriptor snapshots and return status through `ctx->retval`.
- Risks: `struct hid_bpf_probe_args` bakes in a 4096-byte descriptor buffer, so any ABI/layout change is high impact; the file gives no helper behavior itself, only declarations/macros.
- Study notes: the `probe` path is separate from runtime event hooks. Visible programs use it to reject already-fixed kernels or mismatched interfaces before attaching.

## `sources/bpf-next/drivers/hid/bpf/progs/hid_bpf_async.h`
- Purpose: shared async/workqueue support for HID-BPF programs using BPF timers and BPF workqueues.
- Important symbols/configuration: required compile-time `HID_BPF_ASYNC_MAX_CTX`, `enum hid_bpf_async_state`, `struct hid_bpf_async_map_elem`, global map `hid_bpf_async_ctx_map`, wrapper macros `HID_BPF_ASYNC_CB`, `HID_BPF_ASYNC_FUN`, `HID_BPF_ASYNC_INIT`, `HID_BPF_ASYNC_DELAYED_CALL`, and helpers `hid_bpf_async_find_empty_key`, `hid_bpf_async_get_ctx`, `hid_bpf_async_delayed_call`, `hid_bpf_async_call`.
- Dependencies: depends on `hid_bpf_allocate_context` / `hid_bpf_release_context`, BPF timer APIs, BPF workqueue APIs, `bpf_for`, and the `guard(bpf_spin)` cleanup guard from `hid_bpf_helpers.h`.
- Integration role: it provides a reusable pattern where a program claims a slot in `hid_bpf_async_ctx_map`, stores the HID ID, and later runs deferred work with a reconstructed `hid_bpf_ctx`.
- Risks: failure paths after reserving a slot do not visibly reset the state back to `UNSET`, so initialization errors can strand capacity; state changes are only partially lock-protected; there is no visible cancel/free API in this header.
- Study notes: the two-layer callback design matters. The public async callback runs in a workqueue and reconstructs the HID context from the stored `hid` value, which keeps the caller-facing API small but makes state management critical.

## `sources/bpf-next/drivers/hid/bpf/progs/hid_bpf_helpers.h`
- Purpose: central helper header for HID-BPF programs, covering kernel helper declarations, descriptor matching macros, endian conversion, cleanup/guard helpers, udev-property export, bit extraction, and descriptor iteration.
- Important symbols/configuration: helper declarations like `hid_bpf_get_data`, `hid_bpf_hw_request`, `hid_bpf_input_report`; constants `HID_MAX_DESCRIPTOR_SIZE`, `HID_IGNORE_EVENT`; cleanup macros `_cleanup_`, `_release_`, `DEFINE_RELEASE_CLEANUP_FUNC`; `DEFINE_GUARD` and `guard(bpf_spin)`; bus/group constants; `BIT`, `ARRAY_SIZE`; device-matching macros `HID_DEVICE` and `HID_BPF_CONFIG`; udev property macros; `extract_bits`; iterator macros `hid_bpf_for_each_*`.
- Dependencies: includes `vmlinux.h`, libbpf helper headers, Linux errno, and `hid_report_descriptor_helpers.h`.
- Integration role: every visible device program uses pieces of this file, especially `hid_bpf_get_data`, `BIT`, `HID_BPF_CONFIG`, and the shared constants. `hid_bpf_async.h` also builds directly on its guard and helper definitions.
- Risks: a lot of behavior is encoded in macro metaprogramming and BTF layout tricks, so compatibility depends on compiler and loader expectations; `extract_bits()` returns `0` for both “decoded zero” and invalid-field cases; packed/cleanup-based constructs are convenient but verifier- and ABI-sensitive.
- Study notes: the `.hid_bpf_config` machinery is important. It encodes device match data into anonymous types purely for BTF introspection rather than for runtime storage, which is unusual but central to how these programs advertise supported devices.

## `sources/bpf-next/drivers/hid/bpf/progs/hid_report_descriptor_helpers.h`
- Purpose: shared schema for parsed HID report descriptors as exposed to BPF programs.
- Important symbols/configuration: limits `HID_MAX_COLLECTIONS`, `HID_MAX_FIELDS`, `HID_MAX_REPORTS`; `enum hid_rdesc_field_type`; packed structs `hid_rdesc_collection`, `hid_rdesc_field`, `hid_rdesc_report`, `hid_rdesc_descriptor`; field flags such as `is_relative`, `wraps`, `has_null_state`, `is_buffered_bytes`.
- Dependencies: only `vmlinux.h` and compiler attributes are needed here.
- Integration role: this is the data model consumed by helper utilities in `hid_bpf_helpers.h`, especially the field-byte helpers, `extract_bits()`, and the `hid_bpf_for_each_*` iterator macros.
- Risks: the hard maximums mean complex descriptors can only be represented up to fixed bounds; packed structs and bitfields make layout ABI-sensitive; comments note at least one flag (`is_volatile`) is not populated, so consumers must not over-assume completeness.
- Study notes: this file contains no parsing logic, only the in-BPF representation. The union in `hid_rdesc_field` shows the intended dual use for variable fields (`usage_id`) versus array fields (`usage_minimum` / `usage_maximum`).
