# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/xtensa.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/xtensa.c`
Generic Xtensa-backed engine support used by VP. It enumerates classes, allocates channel GPU objects, handles interrupts/hang recovery heuristics, loads firmware named `nouveau/nv84_xuc%03x` into instmem, and programs Xtensa region registers on init. Risks are firmware-name coupling, opaque register programming, and interrupt logic that infers when to enable `FIFO_CTRL` from a narrow register pattern.
