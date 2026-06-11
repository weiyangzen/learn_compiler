# Research: sources/bpf-next/drivers/hid/bpf/progs/hid_bpf.h

Source group: `group-001854-f9ff176455d4`
Grouped report: `Docs/researches/groups/group-001854-f9ff176455d4_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/hid_bpf.h`
- Purpose: tiny shared ABI header for HID-BPF programs.
- Important symbols/configuration: section-name macros `HID_BPF_DEVICE_EVENT` and `HID_BPF_RDESC_FIXUP`, `HID_BPF_OPS(name)` for `.struct_ops.link`, `hid_set_name(...)`, and `struct hid_bpf_probe_args`.
- Dependencies: this file is intentionally minimal and is consumed by device-specific programs plus helper headers.
- Integration role: it standardizes how programs expose struct-ops hooks and how `probe` programs receive descriptor snapshots and return status through `ctx->retval`.
- Risks: `struct hid_bpf_probe_args` bakes in a 4096-byte descriptor buffer, so any ABI/layout change is high impact; the file gives no helper behavior itself, only declarations/macros.
- Study notes: the `probe` path is separate from runtime event hooks. Visible programs use it to reject already-fixed kernels or mismatched interfaces before attaching.
