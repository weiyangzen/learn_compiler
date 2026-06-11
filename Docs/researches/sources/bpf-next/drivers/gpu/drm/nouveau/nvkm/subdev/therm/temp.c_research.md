# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/temp.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/therm/temp.c`
- Purpose: generic threshold state machine, temperature defaults, polling alarm implementation, and emergency-event dispatch.
- Important symbols/deps: `nvkm_therm_sensor_event()`, `nvkm_therm_program_alarms_polling()`, `alarm_timer_callback()`, threshold state getters/setters.
- Integration/risk/study notes: rising/falling threshold transitions can trigger fan boost, downclock, pause, or orderly poweroff. Polling path runs every second, so reaction latency is intentionally coarse unless hardware IRQ thresholds exist.
