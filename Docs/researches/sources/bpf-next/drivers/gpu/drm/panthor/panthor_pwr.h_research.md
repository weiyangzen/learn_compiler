# Research: sources/bpf-next/drivers/gpu/drm/panthor/panthor_pwr.h

Source group: `group-001769-6a0319748bbb`
Grouped report: `Docs/researches/groups/group-001769-6a0319748bbb_research.md`

## `sources/bpf-next/drivers/gpu/drm/panthor/panthor_pwr.h`
- Purpose: minimal external API for Panthor power-control support.
- Important symbols:
  - Initialization/unplug: `panthor_pwr_init()`, `panthor_pwr_unplug()`.
  - Reset/L2 control: `panthor_pwr_reset_soft()`, `panthor_pwr_l2_power_off()`, `panthor_pwr_l2_power_on()`.
  - PM hooks: `panthor_pwr_suspend()`, `panthor_pwr_resume()`.
- Integration role:
  - Consumed by higher-level device suspend/resume/reset logic.
- Study notes:
  - Very small surface area; most policy lives in `panthor_pwr.c`.
