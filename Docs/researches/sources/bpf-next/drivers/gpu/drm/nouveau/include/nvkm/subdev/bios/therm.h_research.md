# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/therm.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bios/therm.h`
Shared thermal/fan BIOS data structures. It models sensor calibration, thresholds, fan trip curves, PWM range, and fan-control mode, with parsers for core/ambient sensors and fan policy. Integration role is the board-data source for `nvkm_therm` and fan control. Risk is that many values are calibration constants, so parse mistakes directly affect thermal safety behavior.
