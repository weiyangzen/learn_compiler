# Research: sources/bpf-next/drivers/block/sunvdc.c

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/sunvdc.c`
Purpose: Sun LDOM virtual disk client driver using VIO/LDC transport to expose hypervisor-backed virtual disks as Linux block devices.

Important symbols/configuration:
- Driver/module identity: `DRV_MODULE_NAME "sunvdc"`, version `1.2`.
- Ring sizing/constants: `VDC_TX_RING_SIZE 512`, `MAX_XFER_BLKS`, `MAX_RING_COOKIES`, retries/timeouts.
- Core object `struct vdc_port` contains VIO state, `gendisk`, ring bookkeeping, geometry/capability metadata, and blk-mq tag set.
- Handshake/version logic via `vdc_versions[]`, `vdc_send_attr()`, `vdc_handle_attr()`.
- Request path: `vdc_queue_rq()` -> `__send_request()` -> `__vdc_tx_trigger()`.
- Generic control requests: `generic_request()` for flush, WCE, VTOC, disk geometry, etc.
- Reset/recovery: `vdc_ldc_reset`, delayed reset timer, requeue inflight requests.

Dependencies:
- SPARC VIO/LDC infrastructure, block layer, CD-ROM ioctls for virtual optical media.

Integration role:
- Hypervisor transport client translating blk-mq requests into VIO descriptor-ring operations.
- Negotiates disk capabilities during handshake and then creates the disk node.

Risks:
- Transport/ring management is highly stateful and architecture-specific.
- Several paths rely on shared-memory ordering and explicit `wmb()` before peer-visible descriptor state changes.
- `vdc_nack()` is a stub, so negative data-path acknowledgments appear unimplemented here.
- Queue stop/restart depends on ring occupancy thresholds; exhaustion handling is manual.

Study notes:
- Optical-media support is surfaced through `CDROM_GET_CAPABILITY`/`CDROMMULTISESSION` only when vdisk media type indicates CD/DVD.
- `probe_disk()` falls back to `VD_OP_GET_DISKGEOM` for older protocol versions.
- MP-group handling avoids probing duplicate ports belonging to the same multipath group.
