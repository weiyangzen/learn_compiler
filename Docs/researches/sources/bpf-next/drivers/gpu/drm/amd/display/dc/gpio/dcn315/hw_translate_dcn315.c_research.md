# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
DCN3.1.5 translator matching the reduced DDC topology: DDC1..5 plus VGA are supported, DDC6/I2CPAD are not, generic A..G are accepted, HPD1..6 are accepted, and GSL emission is still stubbed out. The manually defined segment constants are ABI-relevant because every translated register offset is computed from them; bad constants would break all GPIO addressing.
