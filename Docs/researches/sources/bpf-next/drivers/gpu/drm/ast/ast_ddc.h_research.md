# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_ddc.h

Source group: `group-001612-df435c8e9adc`
Grouped report: `Docs/researches/groups/group-001612-df435c8e9adc_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_ddc.h`
- Purpose: forward declaration header for AST DDC support.
- Important symbols: `ast_ddc_create(struct ast_device *ast)`.
- Dependencies/integration: lightweight interface consumed by output code elsewhere.
- Risks/study notes: no policy or state is exposed here; all implementation details stay private to `ast_ddc.c`.
