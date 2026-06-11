# Research: sources/bpf-next/drivers/media/test-drivers/visl/visl-debugfs.c

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/visl/visl-debugfs.c`
- Purpose: debugfs support for persisting raw OUTPUT bitstreams as per-buffer blobs, mainly for userspace decoder debugging.
- Important symbols/config: `visl_debugfs_init`, `visl_debugfs_bitstream_init`, `visl_trace_bitstream`, `visl_debugfs_clear_bitstream`, `visl_debugfs_deinit`; state lives in `visl_dev.debugfs_root`, `bitstream_debugfs`, `bitstream_blobs`, `bitstream_lock`.
- Dependencies/integration/risk: uses `vb2_plane_vaddr`, `vb2_get_plane_payload`, debugfs blobs, list management, and is invoked from `visl_device_run()` and stream-stop cleanup. Risk is memory growth: every traced bitstream is duplicated into `vzalloc` memory and retained until explicit clear or device teardown.
