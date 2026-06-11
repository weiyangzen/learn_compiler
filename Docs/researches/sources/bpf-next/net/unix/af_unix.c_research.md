# Research: sources/bpf-next/net/unix/af_unix.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/af_unix.c`
- Purpose: main AF_UNIX socket implementation for stream, datagram, and seqpacket sockets, including bind/connect/accept/send/recv/poll/ioctl/proc iteration and credential/SCM handling.
- Important symbols/config: protocol ops tables (`unix_stream_ops`, `unix_dgram_ops`, `unix_seqpacket_ops`), protos (`unix_dgram_proto`, `unix_stream_proto`), socket tables/hashes, bind helpers (`unix_bind_bsd`, `unix_bind_abstract`, `unix_autobind`), connect paths (`unix_dgram_connect`, `unix_stream_connect`), and core send/recv implementations.
- Dependencies: VFS/path lookup for pathname sockets, SCM and fd-passing support, BPF cgroup hooks, optional OOB support, procfs, per-net registration, and GC hooks from `garbage.c`.
- Integration role: the subsystem’s central implementation. Other `net/unix` files extend it with GC, sysctl, diag, and BPF proto swapping.
- Risks: extremely concurrency-heavy. Hash table locks, per-socket state locks, receive-queue locks, refcounting, and peer wake relays all interact. SCM_RIGHTS passing and delayed GC introduce nontrivial lifetime graphs. Many behavior branches depend on socket type and compile-time options.
- Study notes: read by concern, not top-to-bottom. Start with creation/registration, then bind/connect, then per-type send/recv, then shutdown/poll/ioctl. The comments around locking and historical behavior are unusually informative.
