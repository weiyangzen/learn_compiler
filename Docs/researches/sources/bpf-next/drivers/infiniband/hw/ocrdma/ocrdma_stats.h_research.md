# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_stats.h

Source group: `group-002004-58cb2bb1fde9`
Grouped report: `Docs/researches/groups/group-002004-58cb2bb1fde9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_stats.h`
Purpose: small public header for the stats/debugfs subsystem.

Important symbols/configuration:
- `OCRDMA_MAX_DBGFS_MEM` fixed buffer size for formatted debugfs output.
- `enum OCRDMA_STATS_TYPE` identifies each debugfs/stat view and the reset command channel.
- Exported functions cover debugfs lifecycle, stats resource allocation, per-device stats registration, and PMA counter fill.

Dependencies:
- Includes `linux/debugfs.h`, `ocrdma.h`, and `ocrdma_hw.h`, so it depends on both generic device definitions and hardware-mailbox types.

Integration role:
- Shared interface between `ocrdma_stats.c` and the main driver/module path.
- Provides the type tags stored in `struct ocrdma_stats` instances used as `file->private_data`.

Risks:
- Minimal logic here, but the fixed 4 KiB output assumption constrains every formatter in `ocrdma_stats.c`.
- Any change to `enum OCRDMA_STATS_TYPE` ordering must stay aligned with switch statements in the implementation.

Study notes:
- Read this header only as an API map; all substantive behavior is in `ocrdma_stats.c`.
