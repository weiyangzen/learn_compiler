# Research: sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg-configfs.h

Source group: `group-001903-037b207e257e`
Grouped report: `Docs/researches/groups/group-001903-037b207e257e_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-syscfg-configfs.h`
- Purpose: configfs-side data model for syscfg.
- Important symbols: `CSCFG_FS_SUBSYS_NAME`, wrappers `struct cscfg_fs_config`, `cscfg_fs_feature`, `cscfg_fs_param`, `cscfg_fs_preset`, and init/add/remove prototypes.
- Dependencies: configfs core types plus shared descriptor types from `coresight-syscfg.h`.
- Integration role: provides the per-directory container structs used by `container_of()` in the configfs implementation.
- Risks: these wrappers mostly cache raw descriptor pointers, so correctness depends on descriptor lifetime being longer than configfs object lifetime.
- Study notes: `cscfg_fs_config` is the only wrapper that stores mutable UI state (`active`, `preset`) in addition to the descriptor pointer.
