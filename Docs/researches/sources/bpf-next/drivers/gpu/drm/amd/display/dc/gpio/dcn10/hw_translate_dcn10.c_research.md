# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.c`
DCN1.0 translator using SOC15-style computed register bases. It maps generic/HPD/sync/GSL/DDC blocks much like DCE12, and installs the pair of conversion functions through `dal_hw_translate_dcn10_init()`. Risks are the same asymmetries as earlier translators plus a visible mismatch with the factory: the translator accepts generic A..G while the factory only materializes two generic mux register sets.
