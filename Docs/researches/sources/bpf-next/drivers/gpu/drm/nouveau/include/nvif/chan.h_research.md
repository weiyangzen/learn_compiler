# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/chan.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/chan.h`
Declares the high-level `nvif_chan` object used by user/client-facing channel code, including per-channel function vectors for push, GPFIFO, and semaphore release plus mapped userd/gpfifo/sema state and helpers for ctor/post/wait/kick. It depends on `push.h` and `nvif_map` from `object.h`, integrates as the runtime abstraction over hardware channel classes (`506f`, `906f`, `c36f` variants), and risks center on synchronization, free-space accounting, and variant-specific function pointer correctness.
