# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-vtc.h

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vtc.h`
- Purpose: exported interface for the VTC helper driver.
- Important symbols: size limits `XVTC_MAX_HSIZE/VSIZE`, `struct xvtc_config`, and service prototypes `xvtc_of_get()`, `xvtc_put()`, `xvtc_generator_start()`, `xvtc_generator_stop()`.
- Integration/risk/study notes: consumers only see timing-generator functionality, not detector internals; the config struct encodes exact horizontal/vertical timing boundaries expected by `xvtc_generator_start()`.
