# Research: sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac.h

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac.h`
Purpose: main register/descriptor/type header for the Xilinx LL TEMAC + LocalLink DMA driver.

Important symbols/configuration:
- Option bits `XTE_OPTION_*` define MAC behavior toggles and defaults.
- Large register map covers DMA channels, direct TEMAC registers, indirect TEMAC registers, MII management, and descriptor status bits.
- `struct cdmac_bd` describes the DMA descriptor ABI, including app fields used for completion, checksum, and pointer storage.
- `struct temac_local` holds MAC/PHY state, register access callbacks, DMA ring state, IRQ coalescing settings, and restart work.

Dependencies:
- Netdev, OF/platform, optional PPC DCR accessors, PHY interfaces.

Integration role:
- Shared contract between `ll_temac_main.c` and `ll_temac_mdio.c`.
- Encodes both hardware register layout and driver-private state.

Risks:
- Descriptor fields like `app0..app4` have hardware-defined semantics; any repurposing must preserve DMA expectations.
- `indirect_lock` is explicitly shared across interfaces in one TEMAC block, so lock ownership is cross-device, not purely private.

Study notes:
- The most critical study areas are the indirect register access model and DMA descriptor status/control bits.
