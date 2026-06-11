# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fault.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/fault.h`
Fault subdevice definition for GPU MMU/fault-buffer handling. `struct nvkm_fault` owns fault buffers, a pending-event notification path, work for non-replayable faults, and a user class; `nvkm_fault_data` carries address/engine/client/reason metadata. Integration role is MMU fault reporting and userspace notification. Risk is high because decoded fault metadata drives recovery and debugging.
