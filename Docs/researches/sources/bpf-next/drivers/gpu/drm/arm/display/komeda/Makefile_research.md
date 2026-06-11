# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/Makefile

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/Makefile`
- Purpose: build manifest for the Komeda driver and D71-specific backend.
- Important symbols/configuration: `ccflags-y` includes local `include` directories; `komeda-y` lists common core files; D71 support comes from `d71/d71_dev.o` and `d71/d71_component.o`.
- Dependencies/integration: compiles a single `komeda.o` from generic core plus D71-specific implementation.
- Risks/study notes: the include path setup makes `display/include` effectively part of the internal Komeda API surface.
