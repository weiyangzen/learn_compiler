# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/log.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/log.h`
Debugfs-only infrastructure for tracking logging buffers via `nvif_log` nodes and an `nvif_logs` list, with a shutdown walker and global `gsp_logs`. It integrates with teardown paths for debug logging resources; study note is the contract that `shutdown()` must also unlink the entry.
