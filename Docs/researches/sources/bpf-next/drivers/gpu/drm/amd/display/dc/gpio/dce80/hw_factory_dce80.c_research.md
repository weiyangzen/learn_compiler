# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_factory_dce80.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_factory_dce80.c`
DCE8 factory backend; structurally it is the DCE6 factory updated to `dce_8_0_*` headers. It defines HPD/DDC register tables, leaves generic support unset, and publishes pin counts and function pointers via `dal_hw_factory_dce80_init()`. Main risk is still unchecked `en` indexing and the implicit contract that no generic GPIO operations will be requested on this generation.
