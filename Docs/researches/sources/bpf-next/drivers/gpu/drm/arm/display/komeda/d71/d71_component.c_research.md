# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_component.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/d71/d71_component.c`
- Purpose: D71 hardware-component implementation for block probing, register programming, validation, and debug dumping.
- Important symbols/configuration: `get_resources_id`, `get_valid_inputs`, per-block init/update/disable/dump functions for layers, writeback layers, compiz, scalers, splitter, merger, improc, timing controller; `d71_probe_block`; `d71_pipeline_funcs`.
- Dependencies/integration: depends on `d71_dev.h`, `d71_regs.h`, `komeda_*` core state structs, `malidp_io.h`, framebuffer/color-management helpers. It is the chip backend that translates generic Komeda atomic state into D71 register writes.
- Risks/study notes: dense register programming with many hardware special cases: AFBC address handling, YUV upsampling choice, split-scaling phase math, line-size derivation, and dual-link timing. The most important study path is `*_init` for topology discovery, then `*_update` for runtime programming, then `*_dump` for observability.
