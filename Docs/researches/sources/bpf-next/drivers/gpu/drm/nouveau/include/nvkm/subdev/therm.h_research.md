# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/therm.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/therm.h`
Thermal-management subdevice. `struct nvkm_therm` includes alarms, trip state, fan control hooks, BIOS sensor data, emergency callbacks, I2C sensor client, attribute accessors, and clock-gating state; enums define threshold directions, attributes, and fan modes. Integration role is thermal monitoring, throttling, and fan management. Risks are safety-critical threshold handling and interaction with clock/voltage policies.
