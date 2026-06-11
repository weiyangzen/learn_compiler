# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bus.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/bus.h`
Bus subdevice definition plus hardware-sequencer API. `nvkm_hwsq_*` functions expose a tiny script builder for register writes, waits, vblank waits, and nanosecond delays. Integration role is low-level bus/setup sequencing during init or script execution. Risk is ordering/timing correctness in the sequencer path.
