# Research: sources/bpf-next/include/net/iucv/af_iucv.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/iucv/af_iucv.h`
Socket-layer header for the s390 IUCV address family: socket states, sockaddr format, transport header (`af_iucv_trans_hdr`), per-socket struct (`iucv_sock`), skb control block, options, and list container definitions. It depends on the lower-level `net/iucv/iucv.h`, generic socket/poll/list types, and integrates AF_IUCV sockets with IUCV paths/messages plus an optional Hiper transport mode. Risks are architecture/s390 specificity, packed transport header layout, queueing/state management split across socket/message queues, and atomic counters for in-flight sends; study how `iucv_sock` maps kernel socket lifecycle onto `iucv_path` events.
