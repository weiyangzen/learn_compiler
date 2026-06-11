# Research: sources/bpf-next/drivers/hid/bpf/hid_bpf_dispatch.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/hid_bpf_dispatch.c`
Core HID-BPF runtime dispatch and kfunc implementation. It dispatches device events, raw requests, output reports, and report-descriptor fixups to attached `hid_bpf_ops`; manages per-device event buffers; exposes kfuncs like `hid_bpf_get_data()`, `hid_bpf_allocate_context()`, `hid_bpf_hw_request()`, `hid_bpf_hw_output_report()`, and `hid_bpf_input_report()`; and registers BTF kfunc sets for struct_ops and syscall programs. Dependencies include HID core internals via `hid_ops`, SRCU/RCU list walking, BTF, and BPF verifier-visible interfaces. Risks/study points: recursion prevention uses `from_bpf`, buffer bounds are manually enforced, and some failure paths intentionally degrade to “feature unavailable” instead of failing module init because breaking HID globally is avoided.
