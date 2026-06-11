# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/pmu.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/subdev/pmu.h`
PMU subdevice definition. It embeds a Falcon plus high/low-priority command queues, a message queue, WPR-ready completion, send buffer state, and receive work/wait structures; helpers send PMU messages, control PGOB, and expose MEMX script-building operations. Integration role is firmware-mediated power/memory management. Risks are queue protocol correctness and synchronization between host workqueues and firmware replies.
