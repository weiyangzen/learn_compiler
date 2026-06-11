# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_therm.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/ref/gb202/dev_therm.h`
GB202 thermal/I2CS scratch register definitions, especially the alias expressing FSP boot-complete status with success/failure constants. It integrates with firmware bring-up/status polling; risk is that the aliasing is semantic only, so callers must know they are reading a shared scratch register rather than a dedicated status register.
