# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/auxch.h`
- Purpose: AUX framework interface and logging helpers.
- Important symbols/config: `nvkm_i2c_aux_func`, public ctor/new/del/init/fini/xfer prototypes, backend factory declarations, and `AUX_ERR/DBG/TRACE`.
- Dependencies: `pad.h`.
- Integration role: contract between generic AUX core and per-generation/per-bridge AUX backends.
- Risks: `nvkm_i2c_aux_autodpcd()` ignores its `enable` argument and always passes `false`, which looks like a bug in this inline helper as written.
- Study notes: that `autodpcd` helper is worth double-checking against callers because both g94/gm200 backends rely on it.
