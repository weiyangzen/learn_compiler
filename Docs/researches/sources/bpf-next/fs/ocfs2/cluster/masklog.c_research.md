# Research: sources/bpf-next/fs/ocfs2/cluster/masklog.c

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/masklog.c`
Implements runtime-configurable logging masks via sysfs and the backing globals used by `mlog()` macros. Important pieces are `mlog_and_bits`, `mlog_not_bits`, `__mlog_printk()`, the generated per-mask attributes, and `mlog_sys_init()/mlog_sys_shutdown()`. It integrates with the cluster `o2cb` kset and provides the debug control plane for all files including `masklog.h`; risks are mostly operational, such as changing logging dynamically across CPUs and maintaining the attribute table in sync with mask definitions. Study notes: this file is simple but central for understanding OCFS2’s pervasive `mlog*` diagnostics.
