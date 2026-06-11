# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/base.c

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/base.c`
- Purpose: common PMU subdevice framework: firmware selection, falcon queue manager setup, send/recv/intr dispatch, and lifecycle.
- Important symbols: `nvkm_pmu_fan_controlled()`, `nvkm_pmu_pgob()`, `nvkm_pmu_send()`, workqueue callback `nvkm_pmu_recv()`, `nvkm_pmu_ctor()/new_()`.
- Dependencies: firmware loader, falcon core/queue APIs, timer, Linux workqueues/completions/mutexes.
- Integration role: all PMU chip backends provide `struct nvkm_pmu_func`/fwif tables and instantiate through this file.
- Risks: PMU capability depends on firmware choice (`pmu->func->code.size`); constructor allocates multiple queues and bails on first failure without local cleanup details visible here.
