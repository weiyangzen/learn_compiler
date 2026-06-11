# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr2.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/sddr2.c`
- Purpose: translate BIOS timing data into DDR2 mode-register encodings.
- Important symbols: local `ramxlat` tables `ramddr2_cl` and `ramddr2_wr`; `nvkm_sddr2_calc()` consumes `ram->next->bios` timing versions `0x10`/`0x20` and updates `ram->mr[0]`/`mr[1]`.
- Dependencies/integration: depends on `struct nvkm_ram`, prior MR values, and BIOS timing fields set by FB/RAM code; likely called during reclock/mode programming.
- Risks/study notes: unsupported timing versions or CL/WR values fail with `-ENOSYS`/`-EINVAL`; ODT may be inferred from existing MR state when BIOS timing is absent.
