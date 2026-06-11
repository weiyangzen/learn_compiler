# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_translate_dce60.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_translate_dce60.c`
Purpose: DCE6 translator with legacy support for `GPIO_ID_GPIO_PAD` in addition to DDC/HPD/generic/sync/GSL. `index_from_vector()` is the notable helper: it converts a single-bit mask to a pad index, and `offset_to_id()` uses it for `mmGPIOPAD_A`; `id_to_offset()` mirrors this with `info->mask = (1 << en)`. Risks/study points are the assumption that GPIOPAD masks are one-hot, the use of `BREAK_TO_DEBUGGER()` instead of `ASSERT_CRITICAL`, and the same fixed `offset±{1,2}` derivation used across all supported blocks.
