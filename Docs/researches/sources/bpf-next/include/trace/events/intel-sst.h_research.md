# Research: sources/bpf-next/include/trace/events/intel-sst.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/intel-sst.h`
- Purpose: traces Intel SST IPC messages and mailbox accesses.
- Important symbols: reusable classes `sst_ipc_msg`, `sst_ipc_mailbox`, and `sst_ipc_mailbox_info`, instantiated for TX/RX message words and inbox/outbox data/read/write notifications.
- Dependencies/integration: uses `TRACE_SYSTEM_VAR intel_sst` because `TRACE_SYSTEM` contains a dash. Risk/study note: payloads are raw mailbox words/offsets; semantics depend on SST firmware IPC protocol defined elsewhere.
