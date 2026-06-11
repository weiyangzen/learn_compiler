# Research: sources/bpf-next/samples/hid/hid_mouse.bpf.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hid/hid_mouse.bpf.c`
- Purpose: HID-BPF program that inverts X/Y motion and swaps X/Y usage entries in a mouse report descriptor.
- Key symbols: `hid_y_event()` and `hid_x_event()` mutate incoming report bytes; `hid_rdesc_fixup()` edits descriptor bytes 39 and 41; `.struct_ops.link` object `mouse_invert` binds both hooks.
- Dependencies/integration: uses HID BPF struct-ops sections and `hid_bpf_get_data()` to access mutable HID buffers; userspace loader is `hid_mouse.c`.
- Risks/study notes: byte offsets are device-specific and intentionally brittle; the program logs entire 9-byte reports with `bpf_printk`, which is useful for study but noisy in production.
