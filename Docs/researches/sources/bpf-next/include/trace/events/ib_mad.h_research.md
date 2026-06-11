# Research: sources/bpf-next/include/trace/events/ib_mad.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/ib_mad.h`
- Purpose: large RDMA management-datagram trace surface covering MAD send/receive paths, agents, and OPA/IB SMP direct-route details.
- Important symbols: `ib_mad_send_template`, send-done and recv-done events, `ib_mad_agent_template`, and OPA/IB SMP templates; `create_mad_addr_info()` is an external helper that fills destination/LID/QPN/QKey fields in the raw trace entry.
- Dependencies/integration: depends heavily on RDMA core internals (`ib_mad_send_wr_private`, `ib_mad_qp_info`, `ib_wc`, `opa_smp`, `ib_smp`) and prints many big-endian MAD header fields with `beXX_to_cpu`.
- Risk/study note: this is deep internal observability, not a stable userspace contract; understanding requires matching trace fields to MAD header layouts and send/receive state machines.
