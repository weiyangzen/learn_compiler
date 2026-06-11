# Research: sources/bpf-next/net/sctp/proc.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/proc.c`
Purpose: procfs observability for SCTP stats, endpoints, associations, and remote addresses.

- `sctp_snmp_list[]` defines exported MIB counters; `sctp_snmp_seq_show()` aggregates per-cpu stats into `/proc/net/sctp/snmp`.
- `sctp_seq_dump_local_addrs()` and `sctp_seq_dump_remote_addrs()` format bound and peer addresses, marking primaries with `*`.
- `sctp_eps_seq_*` walks the endpoint hash table and prints endpoint/socket/type/state/local-port/uid/inode/local-addresses for `/proc/net/sctp/eps`.
- `sctp_transport_seq_*` uses an rhashtable iterator wrapper (`struct sctp_ht_iter`) to walk transports safely for both `/proc/net/sctp/assocs` and `/proc/net/sctp/remaddr`.
- `sctp_assocs_seq_show()` prints per-association state, queues, IDs, ports, address lists, heartbeat/stream/retransmit settings, and socket memory counters.
- `sctp_remaddr_seq_show()` prints remote-address-level heartbeat, RTO, retransmit, and state data.
- `sctp_proc_init()` creates the per-net `/proc/net/sctp` subtree and all entries.
- Dependencies: seq_file, procfs, net namespace helpers, endpoint hash table, transport iterator helpers, and SCTP AF address printers.
- Risks: proc iteration mixes RCU, hash locks, and transport refcounting; formatted output assumes primary transport/address pointers are present.
- Study notes: good runtime inspection surface for validating the control/data structures managed by `protocol.c`, `input.c`, and `outqueue.c`.
