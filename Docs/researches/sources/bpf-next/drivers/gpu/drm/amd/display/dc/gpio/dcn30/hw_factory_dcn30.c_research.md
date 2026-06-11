# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_factory_dcn30.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_factory_dcn30.c`
Purpose: DCN3.0 factory with DCN2-style DDC/AUX programming and two generic mux blocks. Dependencies include multiple IP offset/sh-mask headers (`dcn`, `dpcs`, `mmhub`, `nbio`) because the register namespace is spread across IP blocks. Risks mirror DCN2.0: generic pin count is 4 but only two generic register sets exist, `GPIO_ID_GSL` count is 0 despite shared translator recognition, and DDC port shape is encoded through array layout rather than explicit validation.
