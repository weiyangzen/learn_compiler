# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_reg.h

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_reg.h`
- Purpose: register/bitfield catalog for AST VGA/MMIO control and AST DisplayPort-related extended registers.
- Important symbols: IO offsets like `AST_IO_MM_OFFSET`, `AST_IO_VGACRI`; enable/status bits such as `AST_IO_VGAER_VGA_ENABLE`, `AST_IO_VGACRA1_MMIO_ENABLED`, VRAM init status masks, transmitter type encodings in `AST_IO_VGACRD1_TX_TYPE_MASK`, and DP status bits like `AST_IO_VGACRDC_LINK_SUCCESS`.
- Dependencies: only `linux/bits.h`; pure macro header consumed by implementation files.
- Integration role: centralizes hardware ABI constants for AST register programming and status decode.
- Risks: semantics depend entirely on correct chip documentation; several fields are mirrored from other blocks or have special meanings by generation, so misuse is easy.
- Study notes: transmitter type encodings distinguish VBIOS-provided external chips (`SIL164`, `ITE66121`, etc.) from embedded/AST-native DP paths.
