# Research: sources/bpf-next/drivers/scsi/csiostor/csio_scsi.c

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_scsi.c`
Purpose: main Chelsio FCoE SCSI datapath and error-recovery implementation. It builds firmware work requests for SCSI/FCP I/O, runs the per-I/O state machine, handles completions, exposes a few sysfs controls, and owns SCSI host template callbacks.

Important symbols/configuration:
- Global tunables: `csio_scsi_eqsize`, `csio_scsi_iqlen`, `csio_scsi_ioreqs`, `csio_max_scan_tmo`, `csio_delta_scan_tmo`, `csio_lun_qdepth`, internal `csio_ddp_descs`.
- WR builders: `csio_scsi_cmd`, `csio_scsi_read`, `csio_scsi_write`, `csio_scsi_abrt_cls`, plus helpers for FCP payloads and DSGL layout.
- DDP path: `csio_setup_ddp()` falls back to driver-owned buffers when SG entries are not page-aligned/page-contiguous enough for direct placement.
- I/O state machine: `csio_scsis_uninit`, `io_active`, `tm_active`, `aborting`, `closing`, `shost_cmpl_await`.
- Host callbacks: `csio_queuecommand`, `csio_eh_abort_handler`, `csio_eh_lun_reset_handler`, `csio_sdev_*`, `csio_scan_finished`.

Dependencies:
- Linux SCSI core and FC transport APIs.
- Internal hardware/node abstractions from `csio_hw.h`, `csio_lnode.h`, `csio_rnode.h`, `csio_init.h`.
- Queue/WR services from `csio_wr.h`.
- Firmware opcodes/status/layouts from `t4fw_api_stor.h` via included headers.

Integration role:
- Sits between the Linux SCSI midlayer and Chelsio firmware queues.
- Converts `scsi_cmnd` into Chelsio firmware WRs, posts them on egress queues, and translates firmware completion status back into `scsi_done()` results.
- Coordinates higher-level cleanup by gathering active I/Os by lnode/rnode/LUN and driving abort/close/reset flows.

Risks:
- `csio_store_dbg_level()` appears wrong: `if (sscanf(buf, "%i", &dbg_level)) return -EINVAL;` rejects successful parses, and returns `0` instead of `count` on success.
- Multiple paths rely on strict lock rules (`hw->lock`, freelist lock, dropped locks around sleep/callbacks); any caller misuse can corrupt active queues or race completion.
- Abort/close semantics are subtle: the same `ioreq` is reused for the abort WR, so state transitions and `wr_status` rewriting are easy places for regressions.
- DDP fallback mutates `req->nsge` to the number of internal buffers, so later code must not assume it still reflects the original SGL count.

Study notes:
- Read this file as four layers: WR construction, state machine, completion/error translation, then SCSI host/sysfs glue.
- The most important cross-file contract is `cookie = (uintptr_t)req`; completions recover the live `csio_ioreq` from firmware WRs.
- `csio_scsis_shost_cmpl_await` is the special case for I-T nexus loss ordering: completions are delayed until remote-device loss reporting catches up.
