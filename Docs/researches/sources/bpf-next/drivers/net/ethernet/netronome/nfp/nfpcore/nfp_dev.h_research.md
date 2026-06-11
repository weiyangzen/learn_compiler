# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_dev.h

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_dev.h`
- Purpose: device-ID and per-chip-parameter declarations for NFP devices.
- Important symbols/configuration: PCI vendor/device IDs, `enum nfp_dev_id`, and `struct nfp_dev_info` fields separating required generic values from PF-only PCIe/QC details.
- Dependencies/integration: included by transport and driver code that needs to branch on chip family or retrieve chip-specific offsets.
- Risks/study notes: small header, but it is part of the hardware-identification ABI between probe logic and low-level transport code.
