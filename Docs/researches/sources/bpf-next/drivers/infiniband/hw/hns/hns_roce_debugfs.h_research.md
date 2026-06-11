# Research: sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_debugfs.h

Source group: `group-001987-379539306561`
Grouped report: `Docs/researches/groups/group-001987-379539306561_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hns/hns_roce_debugfs.h`
Purpose: declarations for the debugfs support layer.

Important symbols: `struct hns_debugfs_seqfile`, `struct hns_sw_stat_debugfs`, `struct hns_roce_dev_debugfs`, plus init/register/unregister prototypes.

Dependencies: implicit reliance on seq_file and dentry types from users including this header.

Integration role: lightweight interface separating debugfs structure layout from implementation.

Risks/study notes: only software-stat subtree is modeled here; expansion would likely extend `hns_roce_dev_debugfs`.
