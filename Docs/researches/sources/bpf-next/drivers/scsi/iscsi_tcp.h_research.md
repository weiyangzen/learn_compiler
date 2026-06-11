# Research: sources/bpf-next/drivers/scsi/iscsi_tcp.h

Source group: `group-003216-3ea638df0d57`
Grouped report: `Docs/researches/groups/group-003216-3ea638df0d57_research.md`

## `sources/bpf-next/drivers/scsi/iscsi_tcp.h`
- Purpose: private data structures for the software iSCSI/TCP transport.
- Important symbols: `struct iscsi_sw_tcp_send`, `struct iscsi_sw_tcp_conn`, `struct iscsi_sw_tcp_host`, and `struct iscsi_sw_tcp_hdrbuf`.
- Dependencies: includes `libiscsi.h` and `libiscsi_tcp.h`; ties libiscsi task/segment abstractions to a Linux `socket` plus callback bookkeeping.
- Integration role: `iscsi_sw_tcp_conn` is the per-connection private payload attached under `iscsi_tcp_conn`, holding the active socket, RX work item, send segments, saved socket callbacks, CRC state, and simple counters.
- Risks: `sock_lock` only protects socket access from control paths, not all datapath activity; callback fields must stay consistent with the bind/release logic in `iscsi_tcp.c`.
- Study notes: `iscsi_sw_tcp_hdrbuf` reserves room for base header, AHS, and optional digest in a single contiguous task buffer.
