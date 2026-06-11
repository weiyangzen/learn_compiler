# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c

Source group: `group-001393-af8aff7eac18`
Grouped report: `Docs/researches/groups/group-001393-af8aff7eac18_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- Purpose: DCE12/SOC15 timing-generator implementation, modernizing DCE11 logic to `soc15` offset-based register access and adding stricter timing validation.
- Important symbols: `CRTC_REG_UPDATE/SET` macros, `dce120_timing_generator_validate_timing`, `_enable_crtc`, `_setup_global_swap_lock`, `_set_drr`, `_set_test_pattern`, CRC helpers, and `dce120_tg_funcs`.
- Dependencies: SOC15 register access helpers/macros, DCE12 offset/sh-mask headers, Vega10 IP offsets, shared DCE110 timing-generator structures and helpers.
- Integration role: generation-specific TG backend that reuses the DCE110 object layout while overriding register access and some constraints/behaviors.
- Risks: some helper macros look inconsistent (`_4`/`_5` forward `n=3`); several paths still delegate to DCE110 helpers, so behavior is mixed-generation; comments note open questions (`TODO Why this value here ?`).
- Study notes: validation adds minimum vertical blank and sync-width checks; test-pattern and CRC logic are structurally the DCE11 design ported to SOC15 MMIO primitives.
