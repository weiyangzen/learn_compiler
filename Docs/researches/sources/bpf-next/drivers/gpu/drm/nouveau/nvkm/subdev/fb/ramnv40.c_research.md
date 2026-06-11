# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.c

Source group: `group-001748-8e248fe7208c`
Grouped report: `Docs/researches/groups/group-001748-8e248fe7208c_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.c`
**Purpose:** NV40 RAM reclocking backend. **Key symbols/config:** `nv40_ram_calc()` parses the memory PLL from BIOS and computes `ctrl/coef`; `nv40_ram_prog()` blanks active CRTCs around vblank, puts memory into self-refresh, reprograms memory PLL registers for one or more partitions, runs a BIOS reset script from BIT table `M`, then restores display access. **Dependencies/integration:** Uses BIOS PLL/init tables, timer waits, and the `nv40_ram` private struct. **Risks/study notes:** Display-synchronized reclocking is timing-sensitive and this file coordinates several register banks manually.
