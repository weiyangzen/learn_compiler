# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4.h

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cxgb4.h`
- Central internal header for the CXGB4 driver. It defines core adapter state, port/link structures, queue/ring structures, filter specifications, firmware/mailbox helpers, register accessors, constants, and function prototypes spanning most driver subsystems.
- Critical symbols are `struct adapter`, `struct adapter_params`, `struct port_info`, `struct sge` and its queue types, `struct link_config`, `struct filter_entry`, the `MEM_*` and queue sizing enums, inline accessors like `t4_read_reg()`/`t4_write_reg()`, and adapter/netdev conversion helpers.
- Integration role: this is the main dependency hub for the entire CXGB4 source tree, including CLIP and CUDBG. Risks/study notes: the header is very broad and tightly coupled; many structs are effectively cross-module ABI; understanding `adapter->params`, `adapter->sge`, `adapter->tids`, and mailbox helpers is the best entry point for studying surrounding files.
