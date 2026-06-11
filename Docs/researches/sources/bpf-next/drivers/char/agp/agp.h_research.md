# Research: sources/bpf-next/drivers/char/agp/agp.h

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/char/agp/agp.h`
- Purpose: private AGP backend header shared across the AGP subtree.
- Important symbols: `struct agp_bridge_driver`, `struct agp_bridge_data`, aperture size descriptor structs, `struct gatt_mask`, bridge registration APIs, generic helper prototypes, many AGP register/mode constants, and `PGE_EMPTY()`.
- Dependencies: public AGP backend headers plus arch AGP support (`asm/agp.h`).
- Integration role: defines the abstraction layer each chipset driver implements and the shared state the backend manages.
- Risks: global `agp_bridge` encourages singleton assumptions; many helper macros cast raw pointers and require correct `size_type`; backend/chipset code relies heavily on this contract.
- Study notes: understanding `agp_bridge_driver` callbacks is the key to reading any chipset file in this subtree.
