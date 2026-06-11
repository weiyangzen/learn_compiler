# Research: sources/bpf-next/drivers/hid/bpf/progs/Generic__touchpad.bpf.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/Generic__touchpad.bpf.c`
Generic syscall-only HID-BPF program that inspects a multitouch device’s feature report to export a udev property describing pad type. It parses a generated `HID_REPORT_DESCRIPTOR`, finds the `Digitizers/PadType` field, issues `hid_bpf_hw_request()` for the containing feature report, then emits `HID_DIGITIZER_PAD_TYPE` as `Clickpad`, `Pressurepad`, `Discrete`, or `Unknown`. Integration role is as a metadata helper rather than an event fixer. Risk/study point: correctness depends on the descriptor parser-generated symbols and on the device actually supporting a readable feature report with that field.
