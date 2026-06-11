# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`
DCN4.01 translator for a further-pruned topology: generic A..F, HPD1..5, GSL recognition, and only DDC1..4 plus VGA. `id_to_offset()` has the DDC5 cases commented out, rejects I2CPAD and all GSL emissions, and still uses the common offset arithmetic on success. Risk: this translator advertises HPD5 and multiple generic pins, while the paired factory has an undersized HPD register table and sparse generic register coverage.
