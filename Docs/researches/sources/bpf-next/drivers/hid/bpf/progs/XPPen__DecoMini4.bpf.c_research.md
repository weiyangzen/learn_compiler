# Research: sources/bpf-next/drivers/hid/bpf/progs/XPPen__DecoMini4.bpf.c

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/XPPen__DecoMini4.bpf.c`
- Purpose: HID-BPF support for Deco Mini 4 in compatibility mode. It replaces both pad and pen descriptors and remaps pad button reports from keyboard codes into a button bitmap.
- Important symbols/configuration: `RDESC_SIZE_PAD`, `RDESC_SIZE_PEN`, `PAD_REPORT_ID`, the descriptor-value macros `LOGICAL_MAX_X/Y`, `PHYSICAL_MAX_X/Y`, `PRESSURE_MAX`, `pad_buttons[]`, `fixed_pad_rdesc[]`, `fixed_pen_rdesc[]`, `hid_rdesc_fixup_xppen_deco_mini_4`, `hid_device_event_xppen_deco_mini_4`, `probe`.
- Dependencies: uses shared HID-BPF helpers and raw byte descriptors rather than the descriptor-builder DSL.
- Integration role: `probe` accepts either the pad (`177`) or pen (`109`) descriptor for the compatibility-mode interfaces. `hid_rdesc_fixup` swaps in fully rewritten descriptors, and `hid_device_event` normalizes report ID `0x06` into `{id, button_mask, ...}` using the same keycode model as Deco01V3.
- Risks: both descriptors are handwritten byte arrays, so layout mistakes are harder to audit than the macro-based descriptors elsewhere; only compatibility mode is supported even though the comments note a raw mode on a third interface; button 3 remains a bit test in `data[1]`, so the mapping is firmware-format-specific.
- Study notes: the descriptor constants are derived from a 12-byte device-supplied capability blob. The pen descriptor compresses pressure into a 13-bit field followed by 19 bits of padding, which is the kind of layout detail worth checking if debugging userspace parsing.
