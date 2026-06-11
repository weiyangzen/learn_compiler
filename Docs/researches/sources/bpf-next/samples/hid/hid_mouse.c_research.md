# Research: sources/bpf-next/samples/hid/hid_mouse.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/hid/hid_mouse.c`
- Purpose: generic userspace loader/attacher for the mouse HID-BPF sample.
- Key symbols: `get_hid_id()` extracts the HID ID from a sysfs device path by reading `uevent` and parsing the basename suffix; `hid_mouse__open/load/destroy` come from the generated skeleton; struct-ops attach uses `bpf_map__attach_struct_ops()`.
- Dependencies/integration: depends on libbpf skeleton output from `hid_mouse.bpf.c` and on the sysfs HID device layout.
- Risks/study notes: `basename((char *)path)` mutates/aliases the input string and assumes a specific device-name format; there is no explicit link destroy, so cleanup relies on skeleton destruction and process exit.
