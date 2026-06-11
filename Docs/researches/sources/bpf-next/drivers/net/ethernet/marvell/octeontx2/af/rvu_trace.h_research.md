# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.h

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.h`
- Purpose: tracepoint schema for mailbox allocation/send/check/process/wait/status and parse-dump debugging.
- Important symbols: `TRACE_EVENT()` definitions for `otx2_msg_alloc`, `otx2_msg_send`, `otx2_msg_check`, `otx2_msg_interrupt`, `otx2_msg_process`, `otx2_msg_wait_rsp`, `otx2_msg_status`, `otx2_parse_dump`.
- Dependencies: Linux tracepoint macros, PCI naming (`pci_name()`), and mailbox ID decoding via `otx2_mbox_id2name()` from `mbox.h`.
- Integration role: gives both AF and NIC code lightweight observability hooks around the shared mailbox protocol and NIX parse state dumps.
- Risks: some format strings use `%lld` for `u64` fields, which is common in kernel tracepoints but semantically signed. `otx2_parse_dump` accepts mutable `char *msg` though it is only printed.
- Study notes: the header uses the standard kernel trace include pattern (`TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, `define_trace.h`). Consumers call generated `trace_otx2_*` helpers.
