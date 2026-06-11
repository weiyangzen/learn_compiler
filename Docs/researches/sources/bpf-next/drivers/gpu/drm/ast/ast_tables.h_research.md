# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_tables.h

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_tables.h`
- Purpose: static legacy VBIOS-style mode programming tables ported from xf86-video-ast.
- Important symbols: `vbios_stdtable[]` indexed by `TextModeIndex`/`EGAModeIndex`/`VGAModeIndex`/`HiCModeIndex`/`TrueCModeIndex`; each entry bundles sequencer/CRTC/attribute-like byte arrays.
- Dependencies: `ast_drv.h` for `struct ast_vbios_stdtable`, which is not shown here.
- Integration role: lookup data for older VGA/VBIOS register programming paths rather than modern DRM mode generation.
- Risks: table contents are opaque magic values with no inline structure labels beyond comments; correctness depends on exact consumer interpretation.
- Study notes: this is data-only; understanding requires pairing with the code that copies each sub-array into hardware register blocks.
