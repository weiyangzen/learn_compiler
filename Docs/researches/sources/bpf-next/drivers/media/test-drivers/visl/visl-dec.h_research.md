# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-dec.h

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-dec.h`
- Purpose: shared typed view of one VISL decode run. It groups per-codec control pointers and the source/destination vb2 buffers used by `visl_device_run()`.
- Important symbols/config: `struct visl_*_run` per codec, `struct visl_run` union, declarations for `visl_dec_start`, `visl_dec_stop`, `visl_job_ready`, `visl_device_run`.
- Dependencies/integration/risk: binds directly to V4L2 stateless control struct layouts from `linux/v4l2-controls.h`. Study note: this header is the “ABI map” between control-handler state and the tracing/rendering logic.
