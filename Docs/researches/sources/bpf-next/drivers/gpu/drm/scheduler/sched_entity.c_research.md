# Research: sources/bpf-next/drivers/gpu/drm/scheduler/sched_entity.c

Source group: `group-001803-cf4b390b7ee4`
Grouped report: `Docs/researches/groups/group-001803-cf4b390b7ee4_research.md`

## `sources/bpf-next/drivers/gpu/drm/scheduler/sched_entity.c`
Purpose: implementation of scheduler entities, which are per-context software queues feeding jobs into GPU schedulers.

Important symbols/configuration: `drm_sched_entity_init` sets queue state, scheduler selection metadata, fence context pair, and idle completion; `drm_sched_entity_modify_sched`, `drm_sched_entity_set_priority`, and `drm_sched_entity_select_rq` manage runtime scheduler selection; `drm_sched_entity_flush`, `fini`, and `destroy` handle teardown; `drm_sched_entity_pop_job` resolves dependencies, updates `last_scheduled`, pops the queue, and maintains FIFO heap ordering; `drm_sched_entity_push_job` queues work and activates the runqueue; internal kill paths (`drm_sched_entity_kill*`) drain pending jobs on fatal teardown.

Dependencies/integration: depends on `sched_internal.h`, `gpu_scheduler_trace.h`, `drm/gpu_scheduler.h`, `dma_fence`, xarray dependency storage, `spsc_queue`, RCU, and wait/completion primitives. It interacts closely with scheduler runqueues implemented in `sched_main.c`.

Integration role: this is the bridge between client job submission and scheduler execution. It owns dependency wait state, entity-to-runqueue membership, fairness metadata, and job ordering guarantees.

Risks: concurrency is the dominant concern. The file mixes spinlocks, completions, waitqueues, RCU, barriers (`rmb`, `smp_wmb`, `smp_rmb`), and asynchronous fence callbacks. Lifetime handling is subtle in kill/flush paths, especially when converting scheduled fences to finished fences and when setting `sched_job->entity = NULL` after dequeue. `drm_sched_entity_init` also allows initialization before schedulers are fully ready, which is convenient but easy for drivers to misuse.

Study notes: the critical execution path is `drm_sched_entity_push_job` -> scheduler wakeup -> `drm_sched_entity_pop_job`. The kill path is worth separate study because it explains how the subsystem handles process death and dependency cleanup without corrupting fence ordering.
