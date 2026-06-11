# Research: sources/bpf-next/include/linux/udp.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/udp.h`
- Purpose: internal UDP socket/protocol definitions, helpers, and per-socket state extensions over `inet_sock`.
- Important symbols/configuration: `udp_hdr()`, UDP hash table size constants, `udp_hashfn()`, flag enum and bit helpers, `struct udp_prod_queue`, and `struct udp_sock` with encapsulation hooks, GRO hooks, reader queue, tunnel accounting, and per-socket flags. Static keys expose whether UDP encapsulation paths are globally needed.
- Dependencies: networking core (`inet_sock`, `skbuff`, netns hash), UAPI UDP header, optional IPv6 and UDP tunnel configs.
- Integration role: shared internal contract for UDP protocol implementation, GRO/GSO handling, encapsulation sockets, and hash-table membership.
- Risks: behavior changes with config and socket flags; `udp_unexpected_gso()` contains nuanced policy around fraglist/L4 GSO and tunnel sockets, and callers must honor it to avoid passing unsupported packets upward. Some fields exist only when !`CONFIG_BASE_SMALL`.
- Study notes: `udp_sock` starts with `struct inet_sock` for casting; pay attention to flag accessors and the distinction between per-socket GRO acceptance and global `udp_encap_needed()` fast-path gating.
