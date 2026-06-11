# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_sctp.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_sctp.c`
Provides SCTP support: scheduling for new associations, NAT checksum rewriting, explicit checksum verification, SCTP-specific connection state machine, per-port app registration, and per-netns timeout-table allocation. Important parts are `sctp_conn_schedule`, `sctp_snat_handler`/`sctp_dnat_handler`, the event map `sctp_events`, the 3D state-transition table `sctp_states`, `set_sctp_state`, and the exported `ip_vs_protocol_sctp` descriptor. Dependencies include SCTP chunk parsing/checksum helpers, IPVS app hooks, conn accounting, and per-netns protocol-data storage. Risks are high due to protocol complexity: bundled chunk interpretation, state transitions keyed off only early chunks, counter transitions between active/inactive, and checksum handling differences with fragments and NIC offload.
