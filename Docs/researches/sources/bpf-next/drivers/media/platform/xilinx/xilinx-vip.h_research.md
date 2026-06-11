# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-vip.h

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vip.h`
- Purpose: shared register definitions, inline MMIO helpers, common structs, and helper prototypes for Xilinx video IP drivers.
- Important symbols: global min/max size constants, standard sink/source pad IDs, control/timing register macros, `struct xvip_device`, `struct xvip_video_format`, inline helpers for read/write/set/clear/reset/start/stop/suspend/resume/frame size/version print.
- Integration/risk/study notes: this header defines the common ABI all Xilinx subdevice drivers assume. Study it first to understand register conventions, start/reset behavior, and the shared meaning of pad indices and frame-size programming.
