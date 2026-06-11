# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
Purpose: DCN3.1.5 factory with locally hardcoded `DCN_BASE__INST0_SEG*` constants instead of relying on external IP-base headers. Important symbols are the `reg`-prefixed `REG`/`REGI` macros, five-entry HPD table, five DDC ports plus VGA, and two generic mux blocks. Risks: pin counts still advertise generic=4 and DDC=8 while the concrete tables are smaller, so this backend encodes a sparse logical space and requires callers to avoid unsupported indices.
