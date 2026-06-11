# Research: sources/bpf-next/drivers/net/ppp/pptp.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/ppp/pptp.c`
- Purpose: PPTP transport for PPPoX sockets, implementing GRE encapsulation/decapsulation, call-ID channel mapping, PPP channel hookup, and GRE protocol registration.
- Important symbols/configuration: Global call-ID tables `callid_bitmap` and `callid_sock`, channel lookup/add/delete helpers, routing helper `pptp_route_output`, PPP TX/RX paths `pptp_xmit` and `pptp_rcv_core`, GRE ingress handler `pptp_rcv`, socket ops `pptp_ops`, PPP channel ops `pptp_chan_ops`, and module init via `gre_add_protocol` plus `register_pppox_proto(PX_PROTO_PPTP, ...)`.
- Dependencies: PPP channel core, PPPoX generic layer, IPv4 routing/output, GRE/PPTP header helpers from `net/gre.h` and `net/pptp.h`, RCU and bitmap APIs, and security flow classification.
- Integration role: Provides the `PX_PROTO_PPTP` backend under PPPoX. Sockets bind a source call ID/address, connect a destination call ID/address, then exchange PPP frames through GRE over IPv4.
- Risks/study notes: State is split between socket flags (`PPPOX_BOUND`, `PPPOX_CONNECTED`, `PPPOX_DEAD`) and global call-ID tables, so release/destruct paths carefully do `del_chan` plus `synchronize_rcu`. RX accepts limited out-of-order traffic for LCP echo frames. TX modifies PPP payload framing based on `SC_COMP_PROT` and `SC_COMP_AC`, so PPP flag handling materially changes wire format.
