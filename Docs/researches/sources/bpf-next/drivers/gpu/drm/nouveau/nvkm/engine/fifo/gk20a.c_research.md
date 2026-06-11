# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/gk20a.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/gk20a.c`
Very thin Tegra-style specialization: `gk20a_fifo` is mostly a table composition of existing GK110/GK104/GK208 pieces. Purpose is class-ID/config selection, not new behavior; it uses `nv50_fifo_chid_nr` instead of the narrower GK208 limit and leaves `cgrp.user` empty. Risk/study note: any real behavior questions must be answered from the reused implementations, since this file mainly selects them.
