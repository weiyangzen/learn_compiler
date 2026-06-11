# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/fault.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/fault.c`
- Purpose: debugfs-backed fault injection and fault statistics for TX/RX opcode paths.
- Important symbols/config: direction bits `HFI1_FAULT_DIR_*`; seq-file `fault_stats`; `fault_opcodes_{read,write}` to configure opcode bitmaps; `hfi1_fault_init_debugfs()` creates per-device control files such as `enable`, `opcode_mode`, `opcodes`, `skip_pkts`, `skip_usec`, `direction`; runtime gates `hfi1_dbg_should_fault_tx()` / `hfi1_dbg_should_fault_rx()`.
- Dependencies: Linux fault-injection framework (`should_fail`, `fault_create_debugfs_attr`), debugfs, bitmaps, and driver stats/packet/QP types.
- Integration role: `driver.c` and TX paths call the runtime helpers to selectively drop/fault packets for testing while updating per-opcode fault counters.
- Risks: `fault_opcodes_read()` assumes at least one bit is set and does `data[size - 1] = '\n'`; with an empty bitmap that underflows. Fault policy is mutable at runtime and can affect both RX and TX behavior broadly.
- Study notes: the feature is optional and compiled only with both fault-injection configs enabled; otherwise `fault.h` turns it into no-ops.
