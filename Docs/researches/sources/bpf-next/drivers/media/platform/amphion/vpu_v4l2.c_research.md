# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_v4l2.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_v4l2.c`
Implements the Amphion V4L2 mem2mem glue: vb2 queue ops, m2m context setup, format normalization, buffer lifecycle, event delivery, and open/close/device registration. Important symbols include `vpu_try_fmt_common()`, `vpu_process_output_buffer()`, `vpu_process_capture_buffer()`, `vpu_vb2_*` queue callbacks, and `vpu_add_func()` / `vpu_remove_func()`. It depends heavily on videobuf2, `v4l2_m2m`, the instance ops dispatch (`call_vop`/`call_void_vop`), and helper format/resource routines from other Amphion files. Risks/study notes: `vpu_m2m_device_run()` and `job_ready()` are stubs, so scheduling is effectively driver-managed elsewhere; queue callbacks may call processing immediately on enqueue; and buffer-state conventions (`IDLE`, `DECODED`, `ERROR`) are core to correctness.
