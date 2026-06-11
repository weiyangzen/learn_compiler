# Research: sources/bpf-next/drivers/gpu/ipu-v3/ipu-di.c

Source group: `group-001848-093153e0dda6`
Grouped report: `Docs/researches/groups/group-001848-093153e0dda6_research.md`

## `sources/bpf-next/drivers/gpu/ipu-v3/ipu-di.c`
- Programs the Display Interface timing generator: clock source/divider selection, sync counters, progressive/interlaced waveform generation, and panel polarity handling.
- Key interfaces are `ipu_di_adjust_videomode()`, `ipu_di_init_sync_panel()`, `ipu_di_enable()/disable()`, and internal helpers `ipu_di_config_clock()` plus `ipu_di_sync_config_*()`. The DI logic feeds pixel-active/hsync/vsync timing expected by DC.
- Dependencies include the DI clocks (`di0`/`di1`), IPU bus clock, display flags, and DC integration. Risks/study notes: several paths rely on magic offsets documented only in comments; global mutexes serialize all DI instances; the clock-selection path can reprogram the upstream DI clock and accepts about 1% timing error.
