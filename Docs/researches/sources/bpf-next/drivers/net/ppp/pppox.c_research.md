# Research: sources/bpf-next/drivers/net/ppp/pppox.c

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/ppp/pppox.c`
- Purpose: Generic PPPoX socket-family dispatcher and shared helpers for PPPoE/PPTP-style protocols.
- Important symbols/configuration: Global `pppox_protos[PX_MAX_PROTO + 1]`, protocol registration via `register_pppox_proto`/`unregister_pppox_proto`, shared teardown helper `pppox_unbind_sock`, ioctl entry `pppox_ioctl`, family create hook `pppox_create`, and `net_proto_family pppox_proto_family`.
- Dependencies: Socket core (`sock_register`, `sock_unregister`, `sk_alloc` users in subprotocols), module autoloading via `request_module`, PPP channel core (`ppp_unregister_channel`, `ppp_channel_index`), and `if_pppox.h` protocol numbering/state bits.
- Integration role: Central registry layer; protocol drivers such as PPPoE and PPTP plug in a `struct pppox_proto` with `.create`/`.ioctl`, and this file routes socket creation and generic `PPPIOCGCHAN` handling to them.
- Risks/study notes: `pppox_ioctl` indexes `pppox_protos[sk->sk_protocol]` without its own NULL check in the default branch, so correctness depends on protocol sockets only existing after successful protocol registration/create. `pppox_unbind_sock` sets `PPPOX_DEAD` after unregistering the PPP channel, which protocol drivers rely on during release paths.
