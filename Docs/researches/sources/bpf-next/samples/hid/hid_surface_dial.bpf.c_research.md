# Research: sources/bpf-next/samples/hid/hid_surface_dial.bpf.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hid/hid_surface_dial.bpf.c`
- Purpose: HID-BPF program that transforms a Microsoft Surface Dial into a mouse-like device and exposes a BPF “syscall” entry for haptic configuration.
- Key symbols: `hid_event()` zeroes touch/X/Y fields in reports; `hid_rdesc_fixup()` rewrites descriptor usages and resolution/physical fields; global BPF data vars `resolution` and `physical` are set from userspace; `set_haptic()` allocates a HID context and issues GET/SET feature requests.
- Dependencies/integration: uses HID BPF struct-ops, HID kfunc helpers, and a BPF `SEC("syscall")` program invoked from userspace via test-run.
- Risks/study notes: descriptor byte offsets are hardcoded and device-specific; `haptic_data` is global mutable state inside the BPF program; behavior toggles based on whether reported resolution equals `3600`.
