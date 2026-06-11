# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-tpg.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-tpg.c`
- Purpose: V4L2 subdevice driver for the Xilinx Test Pattern Generator, supporting passthrough or internally generated patterns, optional VTC timing generation, and a large control surface.
- Important symbols/deps: `struct xtpg_device`, pattern/timing register macros, `xtpg_s_stream()`, pad format ops, `xtpg_s_ctrl()` for Xilinx-specific controls, `xtpg_parse_of()` validating one- or two-port topology and consistent DT format, optional `xvtc_of_get()` and `timing` GPIO. Uses shared helpers from `xilinx-vip.h` and `xilinx-vtc.h`.
- Integration/risk/study notes: in two-pad mode, source mirrors sink; during streaming the driver locks the pattern mode choice to prevent switching between passthrough and test generation. Risks are mostly DT/topology driven: mismatched in/out formats or unexpected port counts fail probe; Bayer handling is runtime-adjustable only for recognized Bayer codes.
