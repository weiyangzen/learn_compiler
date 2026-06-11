# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core917d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/core917d.c`
- Purpose: `917d` backend built by combining `907d`-era caps/CRC behavior with `917d` head programming.
- Key details: function table uses `core907d_caps_init`, `head917d`, `dac907d`, `sor907d`, and `crc907d`. Integration role: lightweight generation step for Maxwell/Pascal-like hardware classes. Study note: most core semantics are inherited; cursor/head capabilities are where this backend meaningfully differs.
