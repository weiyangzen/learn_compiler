# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-core.c

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-core.c`
- Purpose: VISL module entry/core lifetime code. It defines module parameters, per-codec stateless control descriptors, file operations, mem2mem/media-controller plumbing, and platform probe/remove/init/exit.
- Important symbols/config: `visl_debug`, `visl_transtime_ms`, trace window params, bitstream debugfs params, `tpg_verbose`; codec control tables (`visl_fwht_ctrls`, `visl_mpeg2_ctrls`, `visl_vp8_ctrls`, `visl_vp9_ctrls`, `visl_h264_ctrls`, `visl_hevc_ctrls`, `visl_av1_ctrls`); helpers `visl_find_control*`; lifecycle functions `visl_open`, `visl_release`, `visl_probe`, `visl_remove`.
- Dependencies/integration/risk: tightly coupled to V4L2 mem2mem, media controller, `visl-video.c`, `visl-dec.c`, and debugfs wrappers. `visl_init_ctrls()` builds one handler from `visl_coded_fmts[]`, so format tables and control tables must stay aligned. `VISL_CONTROLS_COUNT` references an unseen `visl_controls` symbol and appears stale/unused.
