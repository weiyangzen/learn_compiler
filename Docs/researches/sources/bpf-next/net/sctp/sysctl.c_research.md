# Research: sources/bpf-next/net/sctp/sysctl.c

Source group: `group-004139-6f9252bd517f`
Grouped report: `Docs/researches/groups/group-004139-6f9252bd517f_research.md`

## `sources/bpf-next/net/sctp/sysctl.c`
Purpose: SCTP sysctl registration and custom proc handlers for per-netns and global SCTP tunables.

Important symbols/configuration: global tables `sctp_table[]` and `sctp_net_table[]`, registration helpers `sctp_sysctl_register()`, `sctp_sysctl_unregister()`, `sctp_sysctl_net_register()`, `sctp_sysctl_net_unregister()`. Custom handlers include `proc_sctp_do_hmac_alg()`, `_do_rto_min()`, `_do_rto_max()`, `_do_udp_port()`, `_do_alpha_beta()`, `_do_auth()`, `_do_probe_interval()`.

Dependencies: `init_net.sctp` defaults, per-net `struct net::sctp`, sysctl core helpers like `proc_dointvec_minmax`, and SCTP control socket / UDP encapsulation helpers (`sctp_udp_sock_stop/start`).

Integration role: exposes runtime kernel tuning knobs under `net/sctp`, with special handling when settings require consistency constraints or live socket/hook updates.

Risks: several handlers manually parse then commit values, so validation depends on `extra1/extra2` staying correctly patched in per-net copies. `proc_sctp_do_udp_port()` serializes updates with `sctp_sysctl_mutex` and restarts sockets; failures partially mutate state and then repair it, so error handling matters. The HMAC handler only accepts `"sha256"` and `"none"`.

Study notes: per-net registration duplicates the table and pointer-adjusts `.data` into the target namespace; that explains the index macros for fields whose min/max references must also be retargeted.
