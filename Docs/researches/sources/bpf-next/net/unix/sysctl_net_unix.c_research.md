# Research: sources/bpf-next/net/unix/sysctl_net_unix.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/sysctl_net_unix.c`
- Purpose: per-netns sysctl registration for AF_UNIX tuning.
- Important symbols/config: single knob `max_dgram_qlen` exposed under `net/unix/max_dgram_qlen`; separate table duplication for non-init namespaces.
- Dependencies: `register_net_sysctl_sz()`, `net->unx.sysctl_max_dgram_qlen`, and `CONFIG_SYSCTL`.
- Integration role: runtime configuration source for datagram receive-queue backlog defaults used in socket creation.
- Risks: registration failure aborts per-net AF_UNIX init; non-init nets allocate a copied ctl table and must free it on unregister.
- Study notes: small but explains where `sk->sk_max_ack_backlog` default comes from in `unix_create1()`.
