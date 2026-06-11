# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_vga.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_vga.c`
- Purpose: DRM encoder/connector setup for AST’s analog VGA output path.
- Important symbols: `ast_vga_output_init()` mirrors the SIL164 path but uses `DRM_MODE_ENCODER_DAC` and `DRM_MODE_CONNECTOR_VGA`.
- Dependencies: same DRM helper stack as `ast_sil164.c`, plus `ast_ddc_create()` and AST connector wrapper types.
- Integration role: analog output backend for AST cards; shares the same “physical status + no-EDID fallback modes” policy as the DVI path.
- Risks: `detect_ctx()` also always reports connected at the API boundary while tracking real DDC state in `physical_status`; user-visible hotplug semantics depend on higher-level AST handling of `epoch_counter` and `physical_status`.
- Study notes: this file is effectively the VGA specialization of the SIL164 logic with different connector/encoder types.
