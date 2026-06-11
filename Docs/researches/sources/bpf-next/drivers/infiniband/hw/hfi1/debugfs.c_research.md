# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/debugfs.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/debugfs.c`
- Purpose: debugfs surface for live driver/hardware introspection and limited hardware manipulation. It exports seq-file views for opcode/QP/context/SDMA stats, raw counters, QSFP/I2C access, ASIC resource flags, 8051 memory, LCB CSRs, and fault-injection hooks.
- Important symbols/config: `hfi1_dbg_root`; seq iterators generated through `DEBUGFS_*` macros; `cntr_ops`/`port_cntr_ops` tables defining file names and file ops; resource-sensitive handlers like `__i2c_debugfs_open()`, `asic_flags_{read,write}()`, `dc8051_memory_read()`, `debugfs_lcb_{read,write}()`, `exprom_wp_*()`.
- Dependencies: Linux `debugfs`, `seq_file`, `fault-inject`, plus many internal helpers from `hfi.h`, `sdma.h`, `fault.h`, `device.h`, and chip-resource APIs declared in `chip.h`.
- Integration role: this is the operator/serviceability layer for the driver. It exposes internal stats gathered in `driver.c`, chip resources from `chip.h`, QSFP/I2C helpers, and fault injection from `fault.c`.
- Risks: several files allow direct hardware mutation from debugfs. `exprom_wp_disabled` is global rather than per-device. `debugfs_lcb_write()` stores 8-byte user values in `unsigned long`, which is width-sensitive. `_rcds_seq_start()` bounds on `n_krcv_queues` while `_rcds_seq_next()` uses `num_rcv_contexts`, so iteration rules are inconsistent. `exprom_wp_debugfs_read()` returns EOF unconditionally.
- Study notes: focus on the file-op tables at the bottom first; they show the supported operational surfaces more clearly than reading every handler top-down.
