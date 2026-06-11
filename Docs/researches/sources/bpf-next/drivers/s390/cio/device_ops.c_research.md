# Research: sources/bpf-next/drivers/s390/cio/device_ops.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/device_ops.c`
- Purpose: exported public CCW device operations API: option toggles, start/halt/clear/resume, transport-mode start helpers, path/channel queries, and DMA helpers.
- Important symbols: `ccw_device_set_options_mask`, `ccw_device_start_timeout_key`, `ccw_device_clear`, `ccw_device_halt`, `ccw_device_resume`, `ccw_device_get_ciw`, `ccw_device_tm_start_timeout_key`, `ccw_device_dma_zalloc/free`.
- Dependencies: relies on device state from `ccw_device_private`, low-level CIO primitives (`cio_start_key`, `cio_clear`, `cio_halt`, `cio_tm_start_key`, `cio_resume`), path data in `subchannel`, and channel-path descriptors via CHP helpers.
- Integration role: this is the external driver-facing façade above the FSM; it enforces state preconditions and sometimes feeds the FSM with `DEV_EVENT_VERIFY` when path-related start failures occur.
- Risks: `fake_irb` queuing during verify can make start calls succeed logically without issuing I/O immediately; callers must understand that `0` can mean deferred completion. `ccw_device_tm_start_timeout_key()` treats non-`ONLINE` as `-EIO`, unlike some command-mode paths.
- Study notes: option bits are split between desired `options.*` and established `flags.*`; verify code later copies `options` into `flags`.
