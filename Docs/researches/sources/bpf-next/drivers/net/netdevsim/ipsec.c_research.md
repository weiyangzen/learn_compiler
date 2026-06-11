# Research: sources/bpf-next/drivers/net/netdevsim/ipsec.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/ipsec.c`
Adds a minimal XFRM offload simulation for netdevsim netdevices. `nsim_ipsec_add_sa()` validates protocol/offload mode, extracts AES-GCM keying material via `nsim_ipsec_parse_proto_keys()`, stores SAs in a fixed-size array, and `nsim_ipsec_tx()` verifies outbound packets reference a live offloaded SA; debugfs `ipsec` dumps installed state. Dependencies are XFRM offload hooks, AEAD metadata, debugfs, and the shared `nsim_ipsec`/`nsim_sa` definitions. Risks/study notes: only ESP/AH crypto offload is accepted, only `rfc4106(gcm(aes))` with 128-bit auth and 128-bit key plus optional 32-bit salt is supported, and teardown warns if SAs remain installed.
