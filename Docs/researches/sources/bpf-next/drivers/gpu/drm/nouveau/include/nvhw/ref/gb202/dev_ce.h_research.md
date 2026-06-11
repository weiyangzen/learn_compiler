# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_ce.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_ce.h`
Single-register reference for GB202 copy-engine GRCE mask configuration. The useful symbol is `NV_CE_GRCE_MASK_VALUE` with init value `0x00f`; likely consumed by bring-up or engine routing code, with study focus on what the 10-bit mask semantically gates because this file alone does not explain it.
