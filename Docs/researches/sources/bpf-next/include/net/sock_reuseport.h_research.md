# Research: sources/bpf-next/include/net/sock_reuseport.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/sock_reuseport.h`
Purpose: shared state and APIs for `SO_REUSEPORT` socket groups and optional BPF-based socket selection. Important symbols: `struct sock_reuseport`, `reuseport_alloc/add_sock/detach_sock`, `reuseport_select_sock()`, `reuseport_attach_prog()`, `reuseport_has_conns()`, and global `reuseport_lock`. Dependencies/integration: extends `struct sock` through `sk_reuseport_cb`, uses RCU for group state and `struct bpf_prog` for selection logic, and is referenced by TCP syncookie overflow tracking. Risks/study notes: group array sizing and closed-socket accounting are easy places for races; track `num_socks`, `num_closed_socks`, `incoming_cpu`, and BPF attachment semantics when following listener fanout.
