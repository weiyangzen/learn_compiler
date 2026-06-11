# Research: sources/bpf-next/arch/x86/include/uapi/asm/amd_hsmp.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/amd_hsmp.h`
Purpose: UAPI for AMD HSMP mailbox messages and metrics-table access. Important symbols: `enum hsmp_message_ids`, `struct hsmp_message`, `enum hsmp_proto_versions`, `hsmp_msg_desc_table[]`, `struct hsmp_metric_table`, `HSMP_IOCTL_CMD`. Dependencies/integration: userspace/kernel contract for an ioctl-driven management interface, with packed layout and message metadata embedded in-header. Risks/study notes: protocol is versioned and table-driven; consumers must align `msg_id`, `num_args`, and `response_sz`, and packed layout is ABI-critical.
