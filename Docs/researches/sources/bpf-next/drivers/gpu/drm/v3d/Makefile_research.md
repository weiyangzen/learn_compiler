# Research: sources/bpf-next/drivers/gpu/drm/v3d/Makefile

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/v3d/Makefile`
- Purpose: build recipe for V3D core plus optional debugfs.
- Important config: object list includes BO, IRQ, MMU, scheduler, perfmon, submit, etc.; `CFLAGS_v3d_trace_points.o := -I$(src)`.
- Integration role: shows driver is split into many subsystems; this subset contains several but not all of them.
