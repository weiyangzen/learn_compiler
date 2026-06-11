# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_type.h

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_type.h`
- NGBE chip-family constants: PCI IDs, subsystem IDs, register/mask definitions, queue/vector limits, EEPROM firmware command IDs, and driver-level capability constants.
- Important values: `NGBE_MAX_VFS_DRV_LIMIT` is 7, `NGBE_MAX_MSIX_VECTORS` is 9, queue defaults/maxima, and interrupt mask bits including `NGBE_PX_MISC_IC_VF_MBOX`.
- Integration role: informs PF probe, reset, MDIO, interrupts, ethtool sizing, and SR-IOV capacity.
- Study note: this file is the main NGBE-family configuration contract; many decisions in `ngbe_main.c` are simple translations of these constants into `struct wx`.
