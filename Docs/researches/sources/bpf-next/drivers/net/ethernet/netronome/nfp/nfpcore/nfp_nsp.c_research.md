# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp.c

Source group: `group-002607-53862780c733`
Grouped report: `Docs/researches/groups/group-002607-53862780c733_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp_nsp.c`
- Purpose: transport and command execution layer for the NFP Service Processor (NSP) management interface.
- Important symbols/configuration: NSP CSR offsets and bitfields (`NSP_STATUS`, `NSP_COMMAND`, default buffer config, DMA capability CSR); command enums for reset, FW load, ETH rescan/control, HWInfo, sensors, EEPROM, media, etc.; `struct nfp_nsp` keeps resource lock, ABI version, and mutable ETH-table state; `__nfp_nsp_command()` performs command submission and polling; buffer helpers choose between NSP default buffer and host DMA/SG DMA.
- Dependencies/integration: uses CPP reads/writes plus the resource API for `NFP_RESOURCE_NSP`. Higher-level firmware, ETH-port, sensor, and HWInfo helpers all build on these command helpers.
- Risks: ABI gating is strict on major/minor version. Buffer commands depend on correct default-buffer or DMA capability reporting, and SG DMA has substantial allocation/mapping complexity. Error reporting mixes NSP result codes with Linux errno, so callers need to distinguish transport/protocol failures.
- Study notes: this file is the management-plane equivalent of `nfp6000_pcie.c`; it is central for firmware load and persistent configuration flows.
