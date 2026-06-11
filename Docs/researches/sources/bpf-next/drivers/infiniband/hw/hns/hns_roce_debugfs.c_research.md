# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_debugfs.c

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_debugfs.c`
Purpose: publishes debugfs statistics for the driver.

Important symbols: module root `hns_roce_dbgfs_root`; generic seqfile wrapper `hns_debugfs_seqfile_open()` and `hns_debugfs_seqfile_fops`; `sw_stat_info[]` maps software DFX counters to names; `sw_stat_debugfs_show()` dumps all `atomic64_t` counters.

Dependencies: debugfs, seq_file, PCI naming, `hns_roce_device.h` for the `dfx_cnt` array and debugfs structs.

Integration role: observability layer for runtime software counters such as mailbox usage and resource creation failures.

Risks/study notes: debugfs is read-only and optional, but counter ordering must stay consistent with `enum hns_roce_sw_dfx_stat_index`.
