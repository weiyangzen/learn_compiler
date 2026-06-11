# Research: sources/bpf-next/include/net/kcm.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/kcm.h`
Declares Kernel Connection Multiplexor internals: KCM socket/psock/mux/net structs, stats blocks, TX message tracking, and procfs hooks. Dependencies include skbuff, sockets, `strparser`, workqueues, and the UAPI header; integration role is multiplexing logical message sockets over attached lower transport sockets with separate RX/TX waiter lists and per-net mux registries. Risks are concurrency-heavy queue ownership (`rx_lock`, `lock`, work items, done/unattaching flags) and the split accounting between live and aggregated stats; study how `kcm_sock` and `kcm_psock` pair on RX/TX and when aggregate stats are folded on detach.
