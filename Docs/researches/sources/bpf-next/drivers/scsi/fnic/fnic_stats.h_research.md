# Research: sources/bpf-next/drivers/scsi/fnic/fnic_stats.h

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_stats.h`
Purpose: defines the driver’s statistics schema for I/O, aborts, resets, firmware activity, VLAN/FIP, and misc timing/error counters, plus the debugfs buffer wrapper.

- Important symbols: `struct fnic_stats` aggregates `io_path_stats`, `abort_stats`, `terminate_stats`, `reset_stats`, `fw_stats`, `vlan_stats`, `fc_host_statistics`, and `misc_stats`; `struct stats_debug_info` is the per-open debugfs backing object.
- Configuration/schema details: most counters are `atomic64_t`; `FNIC_MQ_MAX_QUEUES` sizes the per-hardware-queue `ios[]` counter array; timestamps track `last_reset_time` and `last_read_time`.
- Dependencies: FC transport stats types from `<scsi/scsi_transport_fc.h>`.
- Integration role: shared schema consumed by runtime fast paths, reset logic, and the debugfs stats export in `fnic_debugfs.c`.
- Risks: `fnic_debugfs.c` assumes structure layout when partially zeroing `io_stats` and `fw_stats`, so field reordering in this header would have behavioral consequences.
- Study notes: use this header alongside `fnic_debugfs.c` and `fnic_scsi.c` to see which counters are hot-path updated, which are resettable, and which are exported via standard FC host stats versus FNIC-specific debugfs text.
