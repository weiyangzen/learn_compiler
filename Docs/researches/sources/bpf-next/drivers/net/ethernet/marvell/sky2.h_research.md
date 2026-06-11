# Research: sources/bpf-next/drivers/net/ethernet/marvell/sky2.h

Source group: `group-002546-9908dea6eba1`
Grouped report: `Docs/researches/groups/group-002546-9908dea6eba1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/sky2.h`
Purpose: hardware contract header for the Marvell Yukon 2 `sky2` driver. It defines PCI/CSR/GMAC/PHY register offsets, bitfields, descriptor formats, ring metadata, per-port/per-device state, and MMIO/PHY/PCI accessor helpers.

Important symbols/configuration: `ETH_JUMBO_MTU`; the large register enums (`pci_dev_reg_*`, `csr_regs`, GMAC/PHY register blocks); descriptor opcodes like `OP_PACKET`, `OP_LARGESEND`, `OP_RXSTAT`; packed DMA-visible layouts `struct sky2_tx_le`, `sky2_rx_le`, `sky2_status_le`; software state containers `struct tx_ring_info`, `rx_ring_info`, `sky2_port`, `sky2_hw`; capability/quirk flags such as `SKY2_HW_NEW_LE`, `SKY2_HW_RSS_BROKEN`, `SKY2_HW_VLAN_BROKEN`.

Dependencies: Linux kernel net/core and DMA types are assumed (`sk_buff`, `net_device`, `pci_dev`, `napi_struct`, `timer_list`, `work_struct`, DMA unmap helper macros, `u64_stats_sync`, MMIO helpers `readl/write*`). This file also assumes companion C code will supply reset/bring-up logic against these symbolic registers.

Integration role: it is effectively the device ABI for the rest of the driver. The inline helpers (`sky2_read*`, `sky2_write*`, `gma_read*`, `sky2_pci_read*`) centralize register access patterns; the descriptor structs and opcode enums define the exact ring format shared with hardware; `sky2_port`/`sky2_hw` are the main runtime objects other source files will pass around.

Risks: many bit definitions intentionally alias the same bit for different chip families, so using the wrong chip/revision path can silently misprogram hardware; macros that compose addresses (`SK_REG`, `Q_ADDR`, `Y2_QADDR`, `RB_ADDR`) must match the correct bank/port; descriptor structs are `__packed` and little-endian, so host-endian misuse would corrupt DMA state; stats helpers retry because 32/64-bit PHY counter reads are not atomic, which signals potential race sensitivity if callers bypass them.

Study notes: read this as a taxonomy of hardware blocks rather than linearly. The most important clusters are MMIO accessors, queue/RAM buffer definitions, GMAC/PHY register sets, and the `sky2_port`/`sky2_hw` structs that show what the actual driver tracks at runtime.
