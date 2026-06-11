# Research: sources/bpf-next/drivers/hid/bpf/progs/XPPen__Deco01V3.bpf.c

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__Deco01V3.bpf.c`
- Purpose: HID-BPF fixup for Deco 01 V3. It turns the pad’s keyboard-like report stream into a tablet-pad button bitmap and patches the pen descriptor’s incorrect tilt logical range.
- Important symbols/configuration: `PAD_REPORT_DESCRIPTOR_LENGTH`, `PEN_REPORT_DESCRIPTOR_LENGTH`, `PAD_REPORT_LENGTH`, `PAD_REPORT_ID`, `PAD_NUM_BUTTONS`, `fixed_rdesc_pad[]`, `wrong_logical_range`, `correct_logical_range`, `pad_buttons[]`, `xppen_deco01v3_rdesc_fixup`, `xppen_deco01v3_device_event`.
- Dependencies: uses `hid_report_helpers.h` descriptor-construction macros for the replacement pad descriptor, plus generic HID-BPF helpers and `BIT()`.
- Integration role: `hid_rdesc_fixup` branches on descriptor size. For the pad descriptor (`102` bytes), it replaces the whole descriptor with a tablet-function-keys layout. For the pen descriptor (`109` bytes), it conditionally patches the two tilt-range byte sequences in place. `hid_device_event` rewrites report ID `6` from scattered keyboard codes into `{report_id, button_mask, ...}`.
- Risks: pen fixes depend on exact byte offsets `89` and `101` and only apply if the local 4-byte pattern matches; the pad mapping depends on stable firmware keycodes and special-cases button 3 from `data[1] & BIT(2)`; vendor-specific descriptors are intentionally untouched.
- Study notes: the pad rewrite keeps dummy tablet-related fields so the device is classified as a tablet pad, not just a generic keypad. The event logic is purely translational and stateless.
