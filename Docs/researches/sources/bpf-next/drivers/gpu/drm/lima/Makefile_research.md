# Research: sources/bpf-next/drivers/gpu/drm/lima/Makefile

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/Makefile`
Purpose: build manifest for Lima. Important symbols: object list covers device/IP blocks, GEM/VM/scheduler/context, devfreq, and tracing. Integration role: reflects the internal decomposition: core driver plus per-IP modules and memory/scheduling subsystems. Study note: missing files in this subset like `lima_vm.c` or `lima_sched.c` are important dependencies but not visible here.
