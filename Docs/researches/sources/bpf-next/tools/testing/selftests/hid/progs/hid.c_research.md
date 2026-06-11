# Research: sources/bpf-next/tools/testing/selftests/hid/progs/hid.c

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/progs/hid.c`
- Purpose: BPF program bundle used by `hid_bpf.c`, implementing multiple HID struct_ops handlers plus syscall-test entry points to exercise HID-BPF kernel hooks.
- Important symbols/config: exported state `callback_check`/`callback2_check`; struct_ops programs like `hid_first_event`, `hid_change_report_id`, `hid_rdesc_fixup`, filter/change/infinite-loop variants for raw requests and output reports; workqueue-based injection via `hmap`, `struct elem`, `wq_cb_sleepable`; and syscall programs `hid_user_*`.
- Integration/risk/study: naming is intentional: test code looks up struct_ops maps by program name minus `"hid_"`, so `hid_first_event` pairs with `first_event`, `hid_rdesc_fixup` with `rdesc_fixup`, etc. This file is the core behavior model for HID-BPF selftests; key study points are how `hid_bpf_get_data()` mutates packet buffers, when sleepable struct_ops are used (`?struct_ops.s/...`), and how recursive helper calls are used to validate loop prevention.
