# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvif/chanc36f.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvif/chanc36f.c`
Purpose: Hopper/modern-style channel variant using doorbells and NVC36F semaphore methods. Important symbols: `nvif_chanc36f_gpfifo_kick`, `nvif_chanc36f_sem_release`, `nvif_chanc36f_ctor`. Dependencies/integration: layers on 906F semantics but adds `nvif_user` doorbell dispatch after BAR flushes. Risks/study notes: memory-ordering comments are important; kick path intentionally flushes BAR1 writes before doorbell.
