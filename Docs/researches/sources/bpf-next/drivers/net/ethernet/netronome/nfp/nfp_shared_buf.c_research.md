# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_shared_buf.c

Source group: `group-002606-1f4167e1ddae`
Grouped report: `Docs/researches/groups/group-002606-1f4167e1ddae_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_shared_buf.c`
- Purpose: devlink shared-buffer registration and pool get/set support. It reads a firmware-described shared-buffer table from a runtime symbol, registers each shared buffer with devlink, and uses mailbox commands (`NFP_MBOX_POOL_GET/SET`) to read or reconfigure pool properties.
- Integration/risk/study notes: depends on mailbox support (`pf->mbox`), runtime symbols, little-endian firmware descriptors, and devlink SB APIs. Risks are unit-size conversions, short mailbox replies, and keeping host-side registered shared-buffer metadata consistent with the firmware table.
