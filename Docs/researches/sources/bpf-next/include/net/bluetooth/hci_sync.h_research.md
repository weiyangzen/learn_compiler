# Research: sources/bpf-next/include/net/bluetooth/hci_sync.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/hci_sync.h`
- Purpose: synchronous HCI command/request execution API and serialized command-work infrastructure.
- Important symbols: request states `HCI_REQ_*`; `struct hci_request`; sync worker entry `struct hci_cmd_sync_work_entry`; sync send helpers `hci_cmd_sync*`, status variants, queue/run/dequeue/cancel operations; many higher-level sync helpers for advertising, discovery, power, connection management, PA/BIG/CIS, and parameter updates.
- Dependencies/integration: operates on `struct hci_dev` request lock/queues and is included by `hci_core.h`. The header is function-heavy and codifies much of the serialized control-plane sequencing.
- Risks/study notes: comments explicitly warn not to call sync functions with `hdev->lock` held because completions may re-enter paths that need it. This is a deadlock-sensitive API boundary.
