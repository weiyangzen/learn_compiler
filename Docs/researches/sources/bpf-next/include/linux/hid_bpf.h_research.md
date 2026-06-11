# Research: sources/bpf-next/include/linux/hid_bpf.h

Source group: `group-003761-805f7e474c15`
Grouped report: `Docs/researches/groups/group-003761-805f7e474c15_research.md`

## `sources/bpf-next/include/linux/hid_bpf.h`
- Purpose: HID-BPF interface definitions for attaching BPF logic to HID events, report-descriptor fixups, and raw/output requests.
- Important symbols: user-visible `struct hid_bpf_ctx`; internal dispatch abstraction `struct hid_ops`; attach-point bundle `struct hid_bpf_ops`; per-device state `struct hid_bpf`; dispatch/connect/fixup prototypes; configuration limits like `HID_BPF_MAX_PROGS_PER_DEV`.
- Dependencies/integration: depends on BPF core, SRCU, mutexes, HID report/request enums from `uapi/linux/hid.h`, and plugs directly into `struct hid_device` via `struct hid_bpf` in `hid.h`.
- Risks: comments explicitly frame the top part as user-facing API, so field changes are compatibility-sensitive. Callback return values can rewrite sizes or short-circuit core processing, which makes ordering and validation security-critical.
- Study notes: distinguish public attach callbacks (`hid_device_event`, `hid_rdesc_fixup`, `hid_hw_request`, `hid_hw_output_report`) from internal dispatch helpers; `source` tagging is a notable design point for attributing requests.
