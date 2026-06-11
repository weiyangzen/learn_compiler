# Research: sources/bpf-next/drivers/hid/bpf/hid_bpf_struct_ops.c

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/bpf/hid_bpf_struct_ops.c`
Registers HID-BPF as a `bpf_struct_ops` type and enforces verifier/runtime policy for attachable HID programs. Key pieces are member-access validation (`hid_bpf_ops_check_member()` and `hid_bpf_ops_btf_struct_access()`), map value initialization (`hid_bpf_ops_init_member()`), registration/unregistration against a target HID device, and reconnect-on-rdesc-fixup behavior. Integration role is to make `struct hid_bpf_ops` attachable to live HID devices and keep per-device program lists consistent under SRCU/RCU. Risks/study points: only specific fields are writable from BPF, only one `hid_rdesc_fixup` program may exist per device, and attach limits are enforced by `HID_BPF_MAX_PROGS_PER_DEV`.
