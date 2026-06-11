# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgm200.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxgm200.c`
- Purpose: GM200-era AUX backend with different register block from g94.
- Important symbols/config: `gm200_i2c_aux_init()/fini()/xfer()`, `gm200_i2c_aux_func`, `gm200_i2c_aux_new()`.
- Dependencies: generic AUX core, MMIO registers at `0x00d9xx`, and `aux_autodpcd`.
- Integration role: Maxwell/Pascal-style native AUX implementation used by gm200 pad constructors.
- Risks: same fragile magic/timeout/status-decoding pattern as g94; register offsets changed, so copy-paste drift is a risk.
- Study notes: logic is structurally parallel to `auxg94.c`, making the register map difference easy to compare.
