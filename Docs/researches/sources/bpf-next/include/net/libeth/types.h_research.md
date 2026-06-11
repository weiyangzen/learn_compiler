# Research: sources/bpf-next/include/net/libeth/types.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/libeth/types.h`
Defines small libeth common types: hot-path NAPI stats structs for RX/TX/XDP, XDPSQ sharing lock/timer structs, and a compact stash format for partially built `xdp_buff`s across polls. Dependencies are minimal (`workqueue.h` plus implicit XDP use by consumers), and integration role is to give libeth queue helpers stable, compact building blocks without embedding full XDP/kernel objects. Risks are mostly layout/semantic ones: these structs are intended for embedding and aliasing (`raw` flex-array views, stash reconstruction fields), so study consumers to see exact save/restore expectations rather than treating them as standalone APIs.
