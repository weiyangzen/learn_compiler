# Research: sources/bpf-next/drivers/net/ethernet/sun/cassini.h

Source group: `group-002659-934f8cbb221d`
Grouped report: `Docs/researches/groups/group-002659-934f8cbb221d_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/cassini.h`
Purpose: this header is the hardware/driver ABI for the Sun Cassini, Cassini+, and Saturn Ethernet MACs. It defines the MMIO register map, bitfields, descriptor formats, header-parser firmware tables, PHY identifiers, driver-private state, and ring sizing/alignment rules used by the actual driver implementation.

Important symbols/configuration:
- Revision/variant IDs: `CAS_ID_REV2`, `CAS_ID_REVPLUS`, `CAS_ID_REVSATURNB2`; many registers are explicitly split into common, Cassini-only (`REG_MINUS_*`), and Cassini+-only (`REG_PLUS_*`) spaces.
- Major register blocks are grouped by function: global/BIM/interrupts, TX DMA (`REG_TX_*`), RX DMA (`REG_RX_*`), header parser (`REG_HP_*`), MAC (`REG_MAC_*`), MIF/PHY management (`REG_MIF_*`), PCS/SERDES (`REG_PCS_*`), and local bus/entropy device.
- Ring and sizing policy is compile-time: `TX_DESC_RING_INDEX`, `RX_DESC_RING_INDEX`, `RX_COMP_RING_INDEX`, derived sizes/macros such as `DESC_RING_I_TO_S`, `COMP_RING_I_TO_S`, `TX_DESC_RING_SIZE`, plus `#error` checks for valid index ranges.
- DMA/descriptor ABI:
  - `struct cas_tx_desc` and `TX_DESC_*` encode buffer length, checksum offload, SOF/EOF, interrupt request, CRC suppression.
  - `struct cas_rx_desc` carries free-buffer `index` plus DMA `buffer`.
  - `struct cas_rx_comp` and `RX_COMP[1-4]_*` define the receive completion format, including packet sizes, header/data offsets, flow/reassembly metadata, checksum, hash, and error flags.
- Header parser firmware is a compact DSL:
  - `cas_hp_inst_t` describes one parser instruction.
  - `OP_*` and `CL_REG`/`LD_*`/`IM_*`/`ST_FLG` define compare and output opcodes.
  - Multiple static firmware tables are conditionally compiled, e.g. `cas_prog_ip46tcp4tab`, `cas_prog_ip46tcp4nohttptab`, `cas_prog_ip4fragtab`, `cas_prog_workaroundtab`, `cas_prog_encryptiontab`; `CAS_HP_FIRMWARE` is selected by preprocessor defaults.
- Driver state:
  - `struct cas` is the core runtime object, holding locks, MMIO base, ring indices, NAPI, DMA blocks, TX/RX buffer ownership, PHY/link state, reset work/timers, PCI characteristics, and firmware metadata.
  - `struct cas_init_block` lays out the DMA-visible RX completion, RX descriptor, TX descriptor, and TX completion-writeback memory in one aligned block.

Dependencies/integration role:
- This header depends on standard Linux kernel networking and PCI types visible in the struct fields: `spinlock_t`, `mutex`, `napi_struct`, `sk_buff`, `page`, `timer_list`, `work_struct`, `pci_dev`, `net_device`, `dma_addr_t`, `__le64`.
- It is the single source of truth for hardware programming constants and in-memory descriptor layout; any `.c` file touching Cassini hardware will consume these macros and structs directly.

Risks:
- Variant confusion is easy: many registers/fields are valid only on Cassini, Cassini+, or Saturn, and some fields have different meanings across variants.
- The code is highly alignment-sensitive: RX desc/comp rings must be 8 KB aligned, TX desc 2 KB aligned, completion writeback 8-byte aligned; changing ring sizes affects `struct cas_init_block`.
- Bitfield helpers are manual masks/shifts; mistakes in `CAS_BASE`, `CAS_VAL`, or descriptor packing would silently corrupt DMA state.
- Reset and enable sequencing is timing-sensitive; comments document required polling/delays around `REG_SW_RESET`, `REG_MAC_TX_CFG`, `REG_MAC_RX_CFG`, and parser/FIFO diagnostic access.
- The header parser firmware tables are compile-time selected and opaque; behavior changes materially with `USE_HP_*`/`*_DEFAULT` defines.

Study notes:
- Read this file as three layers: hardware register map, DMA descriptor ABI, then driver-private software state.
- The header-parser tables are worth isolating separately; they encode packet classification/reassembly policy more like microcode than ordinary C logic.
- Several comments carry operational rules the implementation must honor; they are as important as the bit definitions.
