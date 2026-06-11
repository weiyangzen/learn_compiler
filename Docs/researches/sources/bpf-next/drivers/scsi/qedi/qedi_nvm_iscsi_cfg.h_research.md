# Research: sources/bpf-next/drivers/scsi/qedi/qedi_nvm_iscsi_cfg.h

Source group: `group-003256-f5123d751297`
Grouped report: `Docs/researches/groups/group-003256-f5123d751297_research.md`

## `sources/bpf-next/drivers/scsi/qedi/qedi_nvm_iscsi_cfg.h`
- Purpose: fixed-layout schema for the QEDI iSCSI NVM image. It defines the on-flash format used for boot configuration, addresses, authentication data, and per-PF/per-target settings.
- Important symbols:
  - Top-level containers: `struct nvm_iscsi_cfg`, `struct nvm_iscsi_block`.
  - Generic controls: `struct nvm_iscsi_generic` with CHAP/DHCP/IPv6/iSNS flags and timeout packing.
  - Initiator/target payloads: `struct nvm_iscsi_initiator`, `struct nvm_iscsi_target`, plus IPv4/IPv6/name/CHAP/LUN unions.
  - Bitfield masks like `NVM_ISCSI_CFG_TARGET_TCP_PORT_MASK`, `NVM_ISCSI_CFG_INITIATOR_VLAN_MASK`, and block-signature/version constants.
- Dependencies/integration:
  - Consumed by `qedi_main.c` for `nvm_get_image()`, boot sysfs rendering, protocol TLVs, and boot target matching.
  - Comments document byte offsets, so this file functions as ABI/schema documentation as much as a C header.
- Risks:
  - Layout sensitivity is high: field order, sizes, and implicit alignment must stay compatible with firmware/NVM expectations.
  - Several names contain typos (`primay_radius_server`, `taget` in some downstream users), which is harmless for ABI but easy to trip over in maintenance.
- Study notes:
  - Treat this as an external binary contract; offset comments are the most important part.
  - The `block[]` layout explains why higher-level code searches by mapped PF and feature bits instead of assuming a single image.
