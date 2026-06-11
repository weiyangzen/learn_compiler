# Research: sources/bpf-next/drivers/block/rnbd/rnbd-clt.h

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnbd/rnbd-clt.h`
Purpose: shared client declarations for RNBD client implementation and sysfs layer.

Important symbols/configuration:
- Reconnect policy constants: `RECONNECT_DELAY 30`, `MAX_RECONNECTS -1`.
- Device states: `DEV_STATE_INIT`, `MAPPED`, `MAPPED_DISCONNECTED`, `UNMAPPED`.
- `RNBD_INLINE_SG_CNT` and `RNBD_RDMA_SGL_SIZE` tune inline SG storage based on `CONFIG_ARCH_NO_SG_CHAIN`.
- Core structs: `rnbd_iu`, `rnbd_cpu_qlist`, `rnbd_clt_session`, `rnbd_queue`, `rnbd_clt_dev`.

Dependencies:
- Includes RTRS API, protocol header, and logging macros.
- Exposes entry points implemented in `rnbd-clt.c` and `rnbd-clt-sysfs.c`.

Integration role:
- Defines the client object model shared across transport, block, and sysfs code.
- `rnbd_iu` packs either block-request or admin-message context into a single transport unit abstraction.

Risks:
- Header-level struct layout is tightly coupled to lifetime/refcount rules in `rnbd-clt.c`; misuse of unions or ref ownership would be easy in future edits.
- `sessname[NAME_MAX]` and `pathname` sizing assumptions are pervasive.

Study notes:
- `rnbd_clt_session` contains both transport/session metadata and shared blk-mq tag set.
- `rnbd_clt_dev` owns per-disk sysfs kobject and `gendisk`, but the session owns the shared tag set.
