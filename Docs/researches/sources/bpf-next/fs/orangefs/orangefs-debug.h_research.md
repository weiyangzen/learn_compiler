# Research: sources/bpf-next/fs/orangefs/orangefs-debug.h

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/orangefs-debug.h`
- Purpose: defines OrangeFS kernel debug mask bits for `gossip_*` logging.
- Important symbols/config: `GOSSIP_*_DEBUG` flags, `GOSSIP_MAX_NR`, `GOSSIP_MAX_DEBUG`.
- Dependencies: shared by kernel module code and potentially userspace builds via conditional includes.
- Integration role: canonical mask namespace used by debugfs/sysfs and logging sites across OrangeFS sources.
- Risks: `GOSSIP_MAX_NR` is fixed at 16, so new categories require coordinated expansion.
- Study notes: categories map directly to subsystem names like `inode`, `file`, `bufmap`, `debugfs`, `sysfs`.
