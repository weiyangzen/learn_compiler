# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.c`
Central version-to-backend dispatcher for GPIO factories. It selects one ASIC-specific `dal_hw_factory_*_init()` based on `enum dce_version`, with an SI-only compile-time guard around DCE6 support, and populates the caller’s `hw_factory`. Study note: this file is the authoritative list of supported GPIO factory backends visible in this subset, including new DCN4.01 and DCN4.2 generations.
