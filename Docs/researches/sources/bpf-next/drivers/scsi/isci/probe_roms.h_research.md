# Research: sources/bpf-next/drivers/scsi/isci/probe_roms.h

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/probe_roms.h`
- Purpose: shared schema/config header for OEM ROM content, user-tunable controller/PHY parameters, firmware naming, and port-configuration mode constants.
- Important symbols: `struct sci_user_parameters`, `struct sci_oem_params`, `struct sci_bios_oem_param_block_hdr`, `struct isci_oem_hdr`, `struct isci_orom`, `enum sci_port_configuration_mode`, `ISCI_FW_NAME`, `ISCI_ROM_SIG`, `ISCI_OEM_SIG`, and ROM version constants.
- ABI/binary-tooling relevance: several structs are `__attribute__((packed))`, so field order and widths are hardware/firmware ABI. `isci_orom` lays out per-controller OEM parameter blocks exactly as loaded from BIOS/EFI/firmware.
- Dependencies: kernel-only section pulls in firmware, PCI, EFI, and `isci.h`; non-kernel fallback exposes only small constant definitions.
- Integration role: central definition point for how OEM data drives startup, especially per-port `phy_mask`, cable/SSC analog tuning, per-PHY SAS addresses, and default max speed generation.
- Risks: because this file defines on-disk/in-firmware layouts, any field change is ABI-breaking. The comments encode semantic constraints not enforced by the types themselves, so validation in runtime code is essential. Mixed kernel/non-kernel branches mean consumers must respect build context.
- Study notes: distinguish `sci_user_parameters` from `sci_oem_params`: the first is runtime/user-facing tuning, the second is persistent OEM ROM data. Port mode selection depends on whether OEM `phy_mask` data is populated.
