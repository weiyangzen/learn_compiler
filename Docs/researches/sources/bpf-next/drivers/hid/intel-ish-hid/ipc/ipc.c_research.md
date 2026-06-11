# Research: sources/bpf-next/drivers/hid/intel-ish-hid/ipc/ipc.c

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/intel-ish-hid/ipc/ipc.c`
- Purpose: MMIO IPC implementation for ISH: register access, interrupt handling, transmit queueing, management messages, reset flow, DMA gating, and device init.
- Important symbols: `write_ipc_from_queue()` drains `wr_processing_list`; `recv_ipc()` handles management opcodes; `_ish_hw_reset()` and `_ish_ipc_reset()` perform recovery; `ish_hw_ops` supplies the transport backend vtable.
- Integration role: this is the core hardware backend consumed by the generic ISHTP layer and the PCI driver.
- Dependencies: `ishtp_device` internals, HBM/client logic, workqueues, PCI PM/reset, and the register macros from `hw-ish-regs.h`.
- Risks: `fw_reset_work` and `ishtp_dev` are file-global singletons, so the implementation appears to assume one active ISH instance. Reset/resume timing uses polling plus global state and is easy to race.
- Study notes: follow the transmit path `ishtp_send_msg()` in bus code -> `dev->ops->write()` -> `write_ipc_to_queue()` -> `write_ipc_from_queue()`. The management path is separate from normal ISHTP client traffic.
