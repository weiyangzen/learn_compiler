# Research: sources/bpf-next/include/scsi/libfc.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/scsi/libfc.h`
- Purpose: main libfc public/internal header defining local-port, remote-port, exchange, discovery, and FCP I/O abstractions plus the driver callback template.
- Important symbols: `struct fc_lport`, `struct fc_rport_priv`, `struct fc_fcp_pkt`, `struct fc_seq`, `struct fc_exch`, `struct fc_disc`, and `struct libfc_function_template`; enums for local-port states, remote-port states, discovery events, and error codes shape libfc state machines.
- Dependencies/integration: pulls together SCSI transport FC APIs, FC protocol headers, `fc_frame.h`, workqueues/timers/refcounts, and lower-level driver hooks. The template exposes send, ELS/CT, DDP, exchange reset, discovery, and FCP callbacks.
- Risks: this header exposes many interacting state machines and callback contracts. Locking is explicit in several comments (`scsi_pkt_lock`, exchange lock), and structures like `fc_exch` mix reference counting, delayed timeouts, callbacks, and response concurrency bookkeeping.
- Study notes: read this in layers: `fc_lport` for topology/state, `fc_rport_priv` for login/discovery, `fc_fcp_pkt` for SCSI I/O, and `fc_exch`/`fc_seq` for transport sequencing. The function-template callbacks define the libfc/LLD boundary.
