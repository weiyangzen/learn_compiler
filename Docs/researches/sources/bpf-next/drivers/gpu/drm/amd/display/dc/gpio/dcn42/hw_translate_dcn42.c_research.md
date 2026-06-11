# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
Purpose: DCN4.2 translator rewritten around new HPD register identities. `offset_to_id()` ignores `mask` and identifies HPD lines solely from `HPD*_DC_HPD_INT_STATUS` offsets; it only supports HPD and DDC1..5/VGA, while `id_to_offset()` supports DDC only and rejects HPD/generic/GSL entirely. Study note: translation is intentionally asymmetric here, matching the hardware’s HPD model but making `dal_gpio_get_pin_info()` unusable for HPD on this generation.
