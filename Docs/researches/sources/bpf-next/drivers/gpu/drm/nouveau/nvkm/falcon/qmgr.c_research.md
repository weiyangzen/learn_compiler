# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/qmgr.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/falcon/qmgr.c`
Falcon queue-manager sequence allocator. It hands out up to `NVKM_FALCON_QMGR_SEQ_NUM` sequence IDs, tracks state/callback/completion lifecycle, and owns the bitset guarding reuse; the main constraint is the small fixed pool of 16 outstanding command sequences.
