# Research: sources/bpf-next/net/unix/af_unix.h

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/af_unix.h`
- Purpose: internal AF_UNIX declarations shared across translation units.
- Important symbols/config: hash constants, `struct unix_skb_parms` plus `UNIXCB(skb)` accessor, GC interfaces (`unix_add_edges`, `unix_del_edges`, etc.), sysctl helpers, BPF recvmsg/proto-update declarations, and exported proto symbols under `CONFIG_BPF_SYSCALL`.
- Dependencies: SCM/file-passing structures, `struct net`, and optional BPF/sysctl builds.
- Integration role: ties together core AF_UNIX code, GC, sysctl, diag, and BPF integration.
- Risks: `unix_skb_parms` must fit in `skb->cb`; that layout is enforced in `af_unix_init()`.
- Study notes: small file, but it defines the key per-skb metadata model used throughout AF_UNIX.
