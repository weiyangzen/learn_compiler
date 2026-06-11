# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/Makefile

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubp/Makefile`
- Purpose: build integration for the `hubp` subcomponent, not HUBBUB itself. It conditionally adds per-generation HUBP object files into the AMD display build.
- Important symbols/configuration: guarded by `CONFIG_DRM_AMD_DC_FP`; defines one variable block per generation (`HUBP_DCN10`, `HUBP_DCN20`, …, `HUBP_DCN42`) and appends each object path into `AMD_DISPLAY_FILES` via `$(AMDDALPATH)/dc/hubp/...`.
- Dependencies: depends on the kernel build environment providing `AMDDALPATH`, `AMD_DISPLAY_FILES`, and the feature config symbol.
- Integration role: confirms that parallel HUBP support exists for the same ASIC families seen in HUBBUB (`dcn30`, `dcn31`, `dcn32`, `dcn35`, `dcn401`, `dcn42`), which helps place the HUBBUB files inside the larger display IP build matrix.
- Risks/study notes: this file is purely declarative build wiring. It shows generation coverage and naming conventions but says nothing about source-level dependency order beyond object inclusion.
