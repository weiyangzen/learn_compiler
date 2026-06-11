# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/spc.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/spc.c`
- Purpose: Smart PC input-population layer for the PMF trusted-application policy engine.
- Key symbols/config: `amd_pmf_populate_ta_inputs()` collects lid state, AC/DC source, SMU metrics, battery data, platform profile mapping, SFH sensor data, and custom BIOS inputs into `struct ta_pmf_enact_table`; ring-buffer consumption is handled by `amd_pmf_get_custom_bios_inputs()`.
- Dependencies/integration: reads PMF metrics buffer via `amd_pmf_send_cmd()`, battery data from power-supply class, lid state from ACPI button code, and SFH sensor data via `amd_get_sfh_info()`; custom BIOS input semantics depend on PMF interface version and data captured in `acpi.c`.
- Risks/study notes: Smart PC custom BIOS inputs are split across two non-contiguous arrays in the TA struct, so helper mapping is easy to get wrong; battery helper loops over `"BATT"` and `"BAT0"` and returns the last successful property value; visible code assumes Smart PC/TA consumers understand units and enum mappings exactly.
