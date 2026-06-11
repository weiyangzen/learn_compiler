# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runl.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runl.c`
Generic runlist management and recovery engine. It resolves current engine ownership (`nvkm_engn_cgrp_get()`), schedules/executes recovery (`nvkm_runl_rc_*`), manages runlist blocking/preemption/update wait, and owns lookup helpers from `chid/cgid/inst` to live channels/groups. Dependencies are wide: `cgrp`, `chan`, `chid`, `runq`, engine reset, memory-backed runlist funcs, and FIFO locks/workqueues. Risks/study notes: recovery is stateful and multi-phase, with atomic flags plus deferred work; channel/group locks are nested under chid/cgid locks; and correctness depends on each generation’s `cxid`, `block/allow`, `preempt`, and `fault_clear` implementations.
