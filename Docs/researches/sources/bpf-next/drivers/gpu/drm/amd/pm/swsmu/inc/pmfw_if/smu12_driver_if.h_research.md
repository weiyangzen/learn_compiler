# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu12_driver_if.h

Source group: `group-001599-4f47cfb7e9cc`
Grouped report: `Docs/researches/groups/group-001599-4f47cfb7e9cc_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu12_driver_if.h`
- SMU12 APU interface header with the same general shape as Van Gogh, but using SMU12 versioning and a different clock/metrics schema.
- Important symbols: `SMU12_DRIVER_IF_VERSION`; `Watermarks_t`; `CustomDpmSettings_t`; `DpmClock_t` and `DpmClocks_t`; `CLOCK_IDs_e`; `SmuMetrics_t`; workload bits; `TABLE_*` values. `SmuMetrics_t` exposes a full `ClockFrequency[CLOCK_COUNT]` array instead of a smaller set of named clocks.
- Dependencies/integration: table IDs document driver/BIOS/tool ownership; `CLOCK_IDs_e` and `CUSTOM_DPM_SETTING_e` are positional contracts for external code. The header assumes standard fixed-width integer types and shared struct layout.
- Risks: units vary by field and comment (`CurrentSocketPower` is documented as `[W]`, while many related values are `[mW]` or `[mA]`), so consumer code must not generalize. No packing directives means ABI safety depends on matching compilation assumptions.
- Study notes: compared with Van Gogh, this file is more generic and clock-centric. The important distinction is that clocks are described as `(Freq, Vol)` pairs and metrics cover a broader clock ID namespace.
