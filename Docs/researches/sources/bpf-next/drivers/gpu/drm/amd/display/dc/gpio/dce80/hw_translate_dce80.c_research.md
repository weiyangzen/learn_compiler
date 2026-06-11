# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_translate_dce80.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_translate_dce80.c`
DCE8 translator, again matching the DCE6 logic including GPIOPAD support via `index_from_vector()`. Dependencies are `dce_8_0_*` and `smu_7_0_1_d.h`; integration is through the shared `hw_translate_funcs` table. Risks are identical to DCE6: one-hot mask assumptions, debug-break failure handling, and no protection if hardware layout diverges from the hardcoded offset arithmetic.
