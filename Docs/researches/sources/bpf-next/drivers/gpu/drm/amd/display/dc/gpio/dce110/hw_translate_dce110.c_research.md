# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.c`
Purpose: ASIC-specific `hw_translate` backend for DCE11 that maps MMIO GPIO register offsets/masks to logical `gpio_id`/enum pairs and back. Important symbols are `offset_to_id`, `id_to_offset`, and static `funcs`; `id_to_offset` also derives `offset_y`, `offset_en`, and `offset_mask` by fixed `+2/+1/-1` arithmetic, so it depends on the legacy register block layout defined in `dce_11_0_*` headers. Integration is through `dal_hw_translate_dce110_init()` assigning `tr->funcs`; risks/study points are the asymmetric DDC handling (offset lookup sets only `en`, not `id`), explicit non-support for power-sequencer/debug registers, and many `ASSERT_CRITICAL(false)` paths that turn bad tables into runtime failures.
