# Research: sources/bpf-next/drivers/hid/bpf/hid_bpf_dispatch.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/hid_bpf_dispatch.h`
Small shared header for the HID-BPF runtime. It defines `struct hid_bpf_ctx_kern` and declares device lookup, event buffer allocation, detach cleanup, and reprobe helpers. Integration role is to share the kernel-side context wrapper and lifecycle entry points with `hid_bpf_struct_ops.c`. Risk/study point: the context wrapper’s `data`/`from_bpf` fields drive recursion and in-place buffer semantics, so it is part of the safety model.
