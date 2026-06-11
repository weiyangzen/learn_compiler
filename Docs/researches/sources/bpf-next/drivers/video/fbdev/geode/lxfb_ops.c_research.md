# Research: sources/bpf-next/drivers/video/fbdev/geode/lxfb_ops.c

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/lxfb_ops.c`
- Hardware programming and power-management implementation for Geode LX: PLL selection, display disable/enable sequencing, full mode programming, palette writes, blanking, and register save/restore across suspend.
- Important symbols are `pll_table[]`, `lx_set_dotpll()`, `lx_set_clock()`, `lx_set_mode()`, `lx_blank_display()`, plus the save/restore helpers that copy GP/DC/VP/FP state and large filter/palette/coefficient memories.
- Risks/study notes: several busy-wait loops have no timeout (`GP_BLT_STATUS` polling); mode programming and restore paths rely on undocumented MSR bits and hardcoded defaults; save/restore uses raw copies from MMIO regions and intentionally skips some registers, so resume behavior is tightly tied to this exact hardware model.
