# Research: sources/bpf-next/drivers/s390/cio/device_pgid.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/device_pgid.c`
- Purpose: path verification and path-group management implementation, including SENSE/SET PGID, NOOP path probing, disband, and steal-lock flows.
- Important symbols: `ccw_device_verify_start`, `verify_start`, `snid_do/callback/done`, `spid_do/callback/start`, `pgid_wipeout_start`, `ccw_device_disband_start`, `ccw_device_stlck`.
- Dependencies: uses `ccw_request`, `pgid` DMA buffers, `subchannel` path masks (`pam`, `opm`, `vpm`), configuration commit via `cio_commit_config`, and FSM callbacks `ccw_device_verify_done`/`ccw_device_disband_done`.
- Integration role: backs `DEV_STATE_VERIFY`, `DEV_STATE_DISBAND_PGID`, and `DEV_STATE_STEAL_LOCK`, deciding which paths are usable and whether pathgroup/multipath can actually be established.
- Risks: fallback logic mutates runtime capability flags (`flags.mpath`, `flags.pgroup`) on `-EOPNOTSUPP`; `pgid_unknown` triggers destructive wipeout/reverify; behavior depends heavily on per-path masks like `path_noirq_mask`, `pgid_valid_mask`, `pgid_todo_mask`.
- Study notes: the verify pipeline is `SENSE PGID` or `NOOP` per path, analyze masks, maybe `SET PGID`, maybe wipe out partial groups, then report to the FSM.
