# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-debug.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-debug.c`
Purpose: debugfs support for `rkisp1`, exposing counters and register dumps plus a sampled input-status histogram. Important symbols are `rkisp1_debug_dump_regs()`, the per-view `*_show` functions created with `DEFINE_SHOW_ATTRIBUTE`, and `rkisp1_debug_{init,cleanup}`.

Dependencies/integration: optional under `CONFIG_DEBUG_FS`, depends on runtime PM to safely read registers only while powered, and publishes counters stored in `struct rkisp1_debug`. Risks/study notes: `input_status` performs 10,000 one-microsecond samples in a debugfs read path, so it is explicitly diagnostic and potentially intrusive.
