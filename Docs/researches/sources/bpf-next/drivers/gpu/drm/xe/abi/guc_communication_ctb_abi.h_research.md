# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_communication_ctb_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_communication_ctb_abi.h`
Defines CTB descriptor and CTB message framing for host↔GuC communication over circular transport buffers. Important symbols are `struct guc_ct_buffer_desc`, CTB status bits, header masks like `GUC_CTB_MSG_0_*`, and HXG embedding limits such as `GUC_CTB_MAX_DWORDS`; it depends on `guc_messages_abi.h` for generic HXG semantics and uses `static_assert` to lock descriptor size to 64 bytes. This is the transport layer beneath many higher-level action ABIs; study wrap/overflow semantics and the separation of sender-owned `tail` vs receiver-owned `head`.
