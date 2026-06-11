# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nic/main.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nic/main.h`
- Purpose: NIC app private-state definitions, mainly optional DCB state.
- Important symbols/configuration: when `CONFIG_DCB` is enabled, `struct nfp_dcb` stores DSCP/priority/TC mappings, rate/ETS state, trust status, and mapped CPP area pointer for the firmware DCB config table; `NFP_DCB_CFG_STRIDE` defines per-vNIC table spacing.
- Dependencies/integration: included by NIC app code; `dcb.c` populates and uses these fields.
- Risks/study notes: build-time `CONFIG_DCB` changes the size/layout of app-private data and whether DCB init hooks do real work.
