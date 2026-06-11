# Research: sources/bpf-next/include/uapi/linux/hyperv.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hyperv.h`
Purpose: Very large Hyper-V guest/host utility ABI covering VSS snapshotting, file copy, and KVP/IP injection messaging.
Important symbols: framework versions, VSS ops and structs (`hv_vss_*`), file-copy ops/headers (`hv_fcopy_*`), KVP pools/ops/status codes, and packed message structs like `hv_kvp_msg`, `hv_kvp_ipaddr_value`, `hv_kvp_ip_msg`.
Dependencies/integration: Includes `<linux/types.h>` only; shared between kernel Hyper-V utility drivers and userspace daemons that complete host/guest transactions.
Risks/study notes: Nearly every message is `__attribute__((packed))`, reflecting wire/host protocol constraints. Comments call out messages larger than `sizeof(struct hv_vss_msg)`, so buffer sizing must follow protocol max sizes, not C struct size.
