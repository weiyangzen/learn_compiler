# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.c`
Purpose: hardware DDC pin implementation, especially pad-mode configuration between I2C and AUX. Key symbols are `set_config()`, the `hw_gpio_pin_funcs` table, and `dal_hw_ddc_init()`/`dal_hw_ddc_get_pin()`; `set_config()` touches pull-down bits, AUX/I2C mode bits, EDID detect polling, and newer DCN2 `AUX_PAD_RXSEL`/`DDC_PAD_I2CMODE` fields when those registers exist. Risks/study notes: behavior is heavily register-layout dependent, VGA and I2CPAD have special cases, and the code assumes the DDC data pin is authoritative for pad-mode programming.
