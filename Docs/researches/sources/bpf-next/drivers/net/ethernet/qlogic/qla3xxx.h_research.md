# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qla3xxx.h

Source group: `group-002625-9b5456e0e8a1`
Grouped report: `Docs/researches/groups/group-002625-9b5456e0e8a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qla3xxx.h`

- Purpose: core hardware contract for the older `qla3xxx` NIC driver. It defines the on-card IOCB formats, MMIO register pages, EEPROM/NVRAM layout, RX/TX queue element formats, and the top-level `struct ql3_adapter`.
- Important symbols:
  - IOCB opcodes and packed request/response structs: `ob_mac_iocb_req`, `ob_ip_iocb_req`, `ib_mac_iocb_rsp`, `ib_ip_iocb_rsp`, plus flag bits for checksum/offload/continuation behavior.
  - Register maps: `struct ql3xxx_common_registers`, `struct ql3xxx_port_registers`, `struct ql3xxx_host_memory_registers`, `struct ql3xxx_local_ram_registers`.
  - Persistent config: `struct eeprom_data` and nested `eeprom_port_cfg`, `eeprom_function_cfg`, `eeprom_bios_cfg`.
  - Runtime queues/buffers: `lrg_buf_q_entry`, `ql_rcv_buf_cb`, `oal`, `ql_tx_buf_cb`.
  - Driver state anchor: `struct ql3_adapter` with PCI/netdev pointers, NAPI, work items, DMA queue state, NVRAM cache, and link/PHY metadata.
- Dependencies visible in the header: Linux DMA mapping helpers (`DEFINE_DMA_UNMAP_*`), networking objects (`sk_buff`, `net_device`, `napi_struct`), PCI, timers, spinlocks, and MMIO annotations. Those must be supplied by the `.c` file include chain.
- Integration role: this file is effectively the device ABI for the driver. The C implementation will build descriptors exactly from these layouts, program the register pages using these offsets, and interpret EEPROM contents using these packed structs.
- Risks:
  - `#pragma pack(1)` and many `__le*` fields mean structure size/alignment must stay exact; casual edits can break firmware/hardware communication.
  - `struct eeprom_bios_cfg` uses C bitfields, which are layout-sensitive and easy to mishandle across compilers/endianness assumptions.
  - Queue/address macros like `LS_64BITS` / `MS_64BITS` and buffer flag overloading rely on exact bit slicing.
  - The file mixes 3022/3032-specific opcodes and port-control bits; callers must select by device/revision correctly.
- Study notes: read this in layers: IOCB wire format first, then page-0/page-1/page-2 register maps, then EEPROM layout, then the runtime `ql3_adapter` object that ties those pieces together.
