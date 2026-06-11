# Research: sources/bpf-next/drivers/bluetooth/btintel_pcie.h

Source group: `group-001072-834cdd0698b2`
Grouped report: `Docs/researches/groups/group-001072-834cdd0698b2_research.md`

## `sources/bpf-next/drivers/bluetooth/btintel_pcie.h`
Purpose: transport-private register map, descriptor layouts, constants, and device state container for Intel Bluetooth PCIe.

Important symbols/configuration:
- CSR register offsets define the hardware programming model: function control, boot stage, sleep control, CI address, mailbox, peripheral memory access, and MSI-X registers.
- Boot-stage bits (`BTINTEL_PCIE_CSR_BOOT_STAGE_*`) and interrupt cause enums are central to setup, PM, and recovery logic.
- Queue sizing is fixed here: `BTINTEL_PCIE_TX_DESCS_COUNT=32`, `BTINTEL_PCIE_RX_DESCS_COUNT=64`, `BTINTEL_PCIE_BUFFER_SIZE=4096`, single MSI-X vector.
- `struct ctx_info` is the firmware-facing DMA context block; `tfd`, `urbd0`, `frbd`, `urbd1`, `rfh_hdr`, `ia`, `txq`, `rxq`, `btintel_pcie_dbgc`, and `btintel_pcie_dump_header` define the transport ABI and in-memory driver layout.
- Inline MMIO helpers (`btintel_pcie_rd_reg32`, `wr_reg32`, `set/clr_reg_bits`, `rd_dev_mem`) are the only register access layer.

Dependencies:
- PCI DMA primitives, Bluetooth HCI types, Linux bit macros, and endianness/packing assumptions.

Integration role:
- Included only by the PCIe transport implementation; it codifies the firmware/driver shared memory contract and debug buffer format.

Risks:
- These structs are hardware ABI. Any padding/alignment mistake would corrupt ring or CI interpretation.
- Several bitfield structs (`ctx_info`, `urbd0`, `urbd1`, `rfh_hdr`) are compiler-layout-sensitive; the code assumes kernel toolchains and packing semantics remain compatible.

Study notes:
- This header is the authoritative reference for the PCIe firmware interface.
- Understanding `ctx_info` plus the queue descriptor structs makes the C implementation much easier to follow.
