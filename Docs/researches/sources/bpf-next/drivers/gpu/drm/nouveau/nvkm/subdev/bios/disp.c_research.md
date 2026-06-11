# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/disp.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/disp.c`
Purpose: parses display script tables reached from BIT `'U'`. Important symbols: `nvbios_disp_table/entry/parse`, `nvbios_outp_*`, `nvbios_ocfg_*`, `nvbios_oclk_match`; output entries carry type/mask plus up to three script pointers. Dependencies/integration: bridges BIOS display tables to runtime output matching and clock-compare selection. Risks/study: matching loops rely on `*ver` being zeroed on failure to terminate properly; older versions force “match any link” behavior.
