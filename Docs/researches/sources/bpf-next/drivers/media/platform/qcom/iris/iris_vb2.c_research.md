# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vb2.c

Source group: `group-002198-13f4d93cf8e6`
Grouped report: `Docs/researches/groups/group-002198-13f4d93cf8e6_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vb2.c`
Implements VB2 queue lifecycle: session admission, queue setup, stream start/stop, buffer validation, and queueing into decode/encode-specific paths. Important behavior includes lazy `session_open()` on first `queue_setup`, power scaling on `start_streaming()` and `qbuf()`, deferred buffer handling before streaming, and synthetic LAST/EOS injection when DRC or drain completes. Integration is the bridge between V4L2 mem2mem and the firmware/session layer; risks include ignored return value from `iris_scale_power(inst)` in `start_streaming()`, state forced to `ERROR` on many path failures, and session-support checks relying on the instance already being linked in the core list.
