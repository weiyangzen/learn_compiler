# Research: sources/bpf-next/include/net/netns/vsock.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/vsock.h`
Stores per-netns vsock port allocation state and network-mode policy (`GLOBAL` vs `LOCAL`), including child-namespace mode and locking policy flags. The notable study point is that `port` is protected by an external lock in `af_vsock.c`, not by anything in this struct.
