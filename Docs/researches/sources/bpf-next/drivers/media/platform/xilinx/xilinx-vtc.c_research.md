# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-vtc.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vtc.c`
- Purpose: driver for the Xilinx Video Timing Controller, mainly exposing generator start/stop services to other drivers and registering itself in a global list for phandle lookup.
- Important symbols/deps: extensive VTC register macros, `struct xvtc_device`, `xvtc_generator_start()`, `xvtc_generator_stop()`, `xvtc_of_get()/xvtc_put()`, `xvtc_register_device()`, probe/remove paths using `xvip_init_resources()`. Shared by TPG through `xilinx-vtc.h`.
- Integration/risk/study notes: there is no V4L2 node here; it is a support component discovered by other IP blocks via `xlnx,vtc`. Risks: `xvtc_of_get()` depends on prior probe/registration and returns `-EPROBE_DEFER` until available; `xvtc_put()` is a no-op, so lifetime is global-driver-managed.
