# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
Purpose: DCN3.2 factory for a five-HPD, five-DDC-port platform. Notable configuration is the dummy DDC slot inserted into `ddc_*_regs_dcn[]` for missing physical ports, followed by a VGA entry; this makes array indices line up with logical enum positions. Risks/study points are that the dummy slot is silently valid from the array’s perspective, generic counts still exceed concrete generic register tables, and correctness depends on callers understanding that some logical DDC indices map to zeroed register definitions.
