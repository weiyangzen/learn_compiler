# Research: sources/bpf-next/net/psp/psp_sock.c

Source group: `group-004123-022784eb3959`
Grouped report: `Docs/researches/groups/group-004123-022784eb3959_research.md`

## `sources/bpf-next/net/psp/psp_sock.c`
- Purpose: socket-side PSP association lifecycle, including attaching RX/TX state to TCP sockets, validating transmit path/device consistency, and reacting to device key rotation.
- Important symbols: `psp_dev_get_for_sock()` infers the PSP device from the route dst; `psp_assoc_create()` allocates per-association state with driver-private tail room; `psp_sock_assoc_set_rx()` installs initial socket state; `psp_sock_assoc_set_tx()` finalizes TX enablement and updates TCP header/MSS accounting.
- Dependencies: TCP internals (`tcp_sk`, `inet_csk`, receive queues), RCU-protected `sk->psp_assoc`, per-device driver ops (`tx_key_add`, `tx_key_del`), and PSP key/association structs from `psp.h`.
- Integration role: this is the runtime data path glue below netlink control. Netlink creates/updates associations through these helpers, and TCP send/receive/timewait handling consults the installed PSP state.
- Risks and study notes: TX install deliberately passes a dummy association to drivers to prevent pointer capture; receive queue compatibility check blocks enabling TX if older unmatched segments remain queued; association free path is deferred through RCU then workqueue because device cleanup needs sleeping locks.
