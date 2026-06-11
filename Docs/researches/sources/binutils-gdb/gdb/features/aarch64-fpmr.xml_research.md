# Research: sources/binutils-gdb/gdb/features/aarch64-fpmr.xml

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/aarch64-fpmr.xml`
Purpose: source XML for the AArch64 `fpmr` register and its FP8-specific control semantics. Important symbols/config: `fp8_fmt`, `osc`, `osm`, `fpmr_flags`, fields `F8S1/F8S2/F8D/OSM/OSC/LSCALE/NSCALE/LSCALE2`. Dependencies/integration: feeds compiled-in descriptions and allows remote stubs to advertise this feature consistently. Risks/study: feature is new and architecture-specific, so compatibility depends on consumers understanding the same field names and sizes.
