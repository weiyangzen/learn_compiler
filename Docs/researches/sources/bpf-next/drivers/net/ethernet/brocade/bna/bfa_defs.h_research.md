# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs.h

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfa_defs.h`
- Purpose: shared management/identity definitions for adapters, IOC attributes/states, manufacturing blocks, PCI classification, and flash partition metadata.
- Key symbols/config: `struct bfa_adapter_attr`, `struct bfa_ioc_attr`, `enum bfa_ioc_state`, `enum bfa_ioc_type`, `struct bfa_mfg_block`, `struct bfa_flash_part_attr`, `struct bfa_flash_attr`; capability masks `BFA_CM_*`; PCI helpers `bfa_asic_id_ct*`.
- Dependencies/integration: includes `cna.h`, `bfa_defs_status.h`, and `bfa_defs_mfg_comm.h`; these types are used by IOC control code, flash code, and any user-visible query/reporting paths.
- Risks/study notes: manufacturing/VPD data mixes fixed-size strings with explicitly big-endian numeric fields; many structs look ABI-like and should not be casually reordered; useful anchor for understanding what the firmware returns in IOC attribute DMA buffers.
