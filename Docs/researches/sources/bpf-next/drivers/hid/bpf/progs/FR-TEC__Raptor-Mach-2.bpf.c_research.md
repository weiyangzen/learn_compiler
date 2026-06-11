# Research: sources/bpf-next/drivers/hid/bpf/progs/FR-TEC__Raptor-Mach-2.bpf.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/FR-TEC__Raptor-Mach-2.bpf.c`
Example HID-BPF program for a specific BETOP/FR-TEC controller. It fixes one report-descriptor byte (`data[177]`) so hat-switch logical max becomes 7 instead of 239, and rewrites runtime joystick reports by dividing `data[33]` by 30 for report ID `0x01`. Integration role is illustrative: it uses `HID_BPF_RDESC_FIXUP`, `HID_BPF_DEVICE_EVENT`, `HID_BPF_OPS`, and a syscall `probe()` guard on descriptor size/content. Risk/study point: offsets are hard-coded to one descriptor layout, so firmware revisions or kernel-side descriptor changes would invalidate the patch.
