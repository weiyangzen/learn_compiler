# Research: sources/bpf-next/drivers/scsi/csiostor/csio_scsi.h

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_scsi.h`
Purpose: public interface and core data structures for the Chelsio SCSI module.

Important symbols/configuration:
- Queue/I/O sizing constants: `CSIO_SCSI_MAX_SGE`, timeout constants, `CSIO_SCSI_IQ_WRSZ`, `CSIO_SCSI_RSP_LEN`.
- `csio_scsi_cmnd(req)` aliases `ioreq->scratch1` to the current `scsi_cmnd *`.
- `struct csio_scsi_stats` tracks datapath and recovery counters.
- `struct csio_scsim` owns active/free/DDP queues plus protocol sizes and lock.
- `enum csio_scsi_ev` and inline wrappers (`csio_scsi_start_io`, `csio_scsi_abort`, etc.) define the state-machine API.
- `struct csio_cmd_priv` is per-command private storage in `cmd_size`.

Dependencies:
- Linux SCSI headers, FC FCP definitions, and internal `csio_defs.h` / `csio_wr.h`.

Integration role:
- Shared contract between SCSI core logic (`csio_scsi.c`) and the rest of the driver.
- Exposes initialization, queue cleanup, completion handling, and queue configuration entry points.

Risks:
- `scratch1`/`scratch2` are weakly typed scratch slots; correctness depends on all users honoring the implicit conventions.
- Inline freelist helpers update stats directly and assume callers already hold the right lock where needed.

Study notes:
- The comment explaining `CSIO_SCSI_MAX_SGE` matters because it ties SGL capacity directly to the 512-byte firmware WR size limit.
- The state-machine helper inlines are minimal wrappers around `csio_post_event()`, so behavior lives in `csio_scsi.c`.
