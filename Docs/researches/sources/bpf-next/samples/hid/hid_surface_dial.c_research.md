# Research: sources/bpf-next/samples/hid/hid_surface_dial.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hid/hid_surface_dial.c`
- Purpose: userspace loader/controller for the Surface Dial HID-BPF program, including optional resolution selection and post-attach haptic setup.
- Key symbols: `-r` sets `resolution`; loader populates `skel->data->resolution` and `physical`; `set_haptic()` runs the BPF `SEC("syscall")` program with `bpf_prog_test_run_opts`.
- Dependencies/integration: relies on generated skeleton APIs and the HID sysfs path parsing approach shared with `hid_mouse.c`.
- Risks/study notes: `physical = resolution / 72` is integer-truncated; like the mouse loader, HID ID extraction assumes a specific basename format and does little validation.
