# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-sensor.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-sensor.c`
- Purpose: source subdevice backed by the V4L2 test-pattern generator, with controls for pattern/flip/brightness/contrast/hue/saturation/OSD mode plus timing controls (`PIXEL_RATE`, `HBLANK`, `VBLANK`) that feed streamer pacing.
- Risks/study notes: frame generation is pull-driven by the streamer thread, not by an interrupt model; `vimc_sensor_process_frame()` overlays diagnostic text based on OSD mode and stream start time; timing calculation converts geometry plus blanking into `fps_jiffies`, so this file is the source of variable frame cadence in VIMC.
