# Research: sources/bpf-next/net/can/j1939/j1939-priv.h

Source group: `group-004042-c7f63514cc86`
Grouped report: `Docs/researches/groups/group-004042-c7f63514cc86_research.md`

## `sources/bpf-next/net/can/j1939/j1939-priv.h`
- Purpose: private J1939 core header defining shared data structures, constants, helper prototypes, and socket/session contracts for the module.
- Important symbols: `struct j1939_priv` holds ECU cache, active transport sessions, socket list, per-device refs, and packet-size limits. `struct j1939_sk_buff_cb` is the skb control block carrying J1939 addressing, offset, flags, priority, and timestamp key. `struct j1939_session` models TP/ETP/simple transport state. `struct j1939_sock` holds bind/connect state, filters, pending-count, and per-socket session queue.
- Configuration/constants: abort/echo timeout macros, session states, packet-size limits (`J1939_MAX_TP_PACKET_SIZE`, `J1939_MAX_ETP_PACKET_SIZE`), transfer types (`J1939_TP`, `J1939_ETP`, `J1939_SIMPLE`), and socket state flags.
- Dependencies: pulls public `linux/can/j1939.h` ABI plus kernel socket infrastructure. It declares interfaces implemented across visible files and the unseen `transport.c`.
- Integration role: this is the module’s internal ABI. `main.c`, `address-claim.c`, `bus.c`, and `socket.c` all rely on the exact layout of `j1939_priv`, `j1939_session`, and `j1939_sk_buff_cb`.
- Risks/study notes: `BUILD_BUG_ON(sizeof(struct j1939_sk_buff_cb) > sizeof(skb->cb))` in the inline accessor makes `skb->cb` size a hard constraint. Many helper contracts assume caller-held locks (`*_locked` naming is meaningful).
