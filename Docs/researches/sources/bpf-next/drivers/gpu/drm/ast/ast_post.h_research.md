# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_post.h

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_post.h`
- Purpose: shared POST/DRAM-training interface and mini data description layer for AST DRAM timing tables.
- Important symbols: `struct ast_dramstruct { u16 index; u32 data; }`; control indices `__AST_DRAMSTRUCT_UDELAY` and `__AST_DRAMSTRUCT_INVALID`; helper macros like `AST_DRAMSTRUCT_INIT()`, `AST_DRAMSTRUCT_UDELAY()`, `AST_DRAMSTRUCT_IS()`.
- Dependencies: forward-declares `struct ast_device`; expects MMIO helpers using `__iomem`; includes only basic kernel types.
- Integration role: common contract between generic POST code and generation-specific DRAM table consumers.
- Risks: header exposes only part of the POST API; generation-specific functions listed here (`ast_2000_set_def_ext_reg`, `ast_2300_set_def_ext_reg`) imply cross-file coupling via shared magic indices.
- Study notes: the DRAM table format mixes actual register writes with pseudo-commands like microsecond delays, so table walkers must branch on `index`.
