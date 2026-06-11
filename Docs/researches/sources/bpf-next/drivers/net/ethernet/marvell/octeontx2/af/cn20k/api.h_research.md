# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/api.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/api.h`
- Purpose: small CN20K-specific AF API header for mailbox-region handling and interrupt setup.
- Important symbols: `struct ng_rvu` extends `struct rvu` state with `mbox_ops` and qmem-backed PF/VF mailbox regions; function prototypes cover mailbox init, region lookup, interrupt registration, enable/disable, and `cn20k_mbox_setup`.
- Dependencies/integration/risk: depends on generic `rvu.h` and is the handshake layer between CN20K-specialized implementations and the common AF core. Study note: the `ng_rvu` attachment shows CN20K support is layered onto, not replacing, the generic RVU structure.
