# Research: sources/bpf-next/tools/testing/selftests/hid/progs/hid_bpf_helpers.h

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/progs/hid_bpf_helpers.h`
- Purpose: local HID-BPF shim header defining BPF-visible HID structs/enums/kfunc prototypes in a way compatible with `vmlinux.h` and CO-RE.
- Important symbols/config: the pre-include macro renaming of kernel types/constants, `BPF_NO_KFUNC_PROTOTYPES`, local definitions of `enum hid_report_type`, `enum hid_class_request`, `struct hid_bpf_ctx`, `struct hid_bpf_ops`, `BPF_F_BEFORE`, and weak kfunc declarations like `hid_bpf_get_data`, `hid_bpf_hw_request`, `hid_bpf_try_input_report`, `bpf_wq_*`.
- Integration/risk/study: this header is ABI-sensitive: it exists because direct `vmlinux.h` exposure is insufficient or conflicting for HID-BPF tests. Study it as the contract layer between the BPF source and kernel-exported kfunc/struct_ops interfaces; any kernel layout drift would surface here first.
