# Research: sources/bpf-next/net/sctp/protocol.c

Source group: `group-004136-196c6ad5688f`
Grouped report: `Docs/researches/groups/group-004136-196c6ad5688f_research.md`

## `sources/bpf-next/net/sctp/protocol.c`
Purpose: core SCTP module/bootstrap for IPv4 plus common global initialization, per-net defaults, address-list management, UDP encapsulation sockets, AF/PF registration, and module lifecycle.

- Global setup includes `sctp_globals`, association IDR/lock, object caches (`sctp_chunk_cachep`, `sctp_bucket_cachep`), memory sysctls, endpoint/bind/transport hash tables, and per-cpu socket counters.
- IPv4 AF/PF implementation lives here: address conversion/validation/comparison helpers, route/source selection (`sctp_v4_get_dst`, `sctp_v4_get_saddr`), transmit path `sctp_v4_xmit()`, PF callbacks (`sctp_pf_inet`), AF callbacks (`sctp_af_inet`), socket ops, and IPv4 protocol registration via `sctp_protocol`.
- `sctp_get_local_addr_list()`, `sctp_free_local_addr_list()`, and `sctp_copy_local_addr_list()` manage per-net cached local addresses used for binding/INIT advertisement.
- Address-change handling uses `sctp_inetaddr_event()` plus the address wait queue (`sctp_addr_wq_mgmt()`, `sctp_addr_wq_timeout_handler()`) to batch auto-ASCONF reactions for bound-all endpoints.
- `sctp_ctl_sock_init()` creates a per-net control socket used for OOTB handling.
- UDP encapsulation support is in `sctp_udp_sock_start()` / `sctp_udp_sock_stop()`, wiring SCTP-over-UDP receive/error handlers into tunnel sockets for IPv4 and optionally IPv6.
- Per-net defaults are established in `sctp_defaults_init()`: RTO ranges, cookie/auth/ADDIP/PR-SCTP/RECONF/ECN defaults, PMTU/autoclose/scope/UDP encapsulation settings, procfs/sysctl/MIB init, and local-address list setup.
- Module init/exit (`sctp_init()`, `sctp_exit()`) order protocol registration carefully across caches, hash tables, sysctls, per-net subsystems, IPv4/IPv6 PFs, protosw entries, control sockets, packet protocols, and offload.
- Dependencies: broad kernel networking surface including IPv4/IPv6 stacks, netns/pernet ops, route lookup, sysctl, procfs, UDP tunnels, ECN/DSCP helpers, and the SCTP subsystem’s internal registries.
- Risks: initialization/rollback ordering is complex; address wait-queue behavior can be surprising under rapid address churn; AF/PF registries are singleton-like globals and rely on disciplined init/exit sequencing.
- Study notes: this is the architectural anchor for the subset. It defines the per-net SCTP environment and registers the IPv4 half of the address-family abstraction that `ipv6.c` completes.
