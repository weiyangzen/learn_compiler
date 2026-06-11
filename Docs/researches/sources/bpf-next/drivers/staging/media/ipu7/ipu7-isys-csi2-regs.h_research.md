# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2-regs.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-isys-csi2-regs.h`
- Purpose: hardware register map and bitmask catalog for IPU7 ISYS CSI-2, covering main interrupt blocks, PHY/CDPHY/DPHY register windows, CSI2 host/adaptation/legacy IRQ blocks, generator/MGC blocks, and common GP registers.
- Important symbols: `IS_MAIN_*` and `IS_IO_*` define MMIO regions; `IS_IO_CDPHY_BASE(i)`, `IS_IO_CSI2_HOST_BASE(i)`, `IS_IO_CSI2_ADPL_PORT_BASE(i)`, `IS_IO_CSI2_ERR_LEGACY_IRQ_CTL_BASE(i)`/`SYNC_...` are the main per-port address constructors.
- Configuration/ABI relevance: enums such as `CSI_FE_MODE_TYPE`, `CSI_FE_INPUT_MODE`, `MGC_CSI_ADPL_TYPE`, and `CSI2HOST_SELECTION` encode hardware programming values used by the driver/firmware boundary.
- Integration role: consumed directly by CSI-2 stream bring-up, IRQ enable/disable, IRQ decoding, PHY configuration, MIPI generator setup, and top-level ISYS IRQ wiring.
- Risks: duplicate macro names exist (`SCRAMBLING`, `SPARE_RW`, `SPARE_RO` redefined in different register groups), so inclusion order and human reading can be error-prone; most register definitions are raw offsets with no typed grouping, making wrong-block accesses easy.
- Study notes: the file separates legacy CSI IRQ flow from newer adapter/host blocks; the `IPU7_*_IRQ_MASK` constants and `IPU7_CSI_RX_SYNC_FS_VC`/`FE_VC` patterns are the key pieces later used in ISR logic.
