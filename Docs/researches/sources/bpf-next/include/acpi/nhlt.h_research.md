# Research: sources/bpf-next/include/acpi/nhlt.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/nhlt.h`
- Purpose: helper layer around NHLT’s variable-length binary layout, providing inline pointer arithmetic, iteration macros, and table search APIs for audio drivers.
- Important symbols: endpoint/format access helpers (`acpi_nhlt_endpoint_fmtscfg`), iterator macros (`for_each_nhlt_endpoint`, `for_each_nhlt_fmtcfg`), and search/match APIs such as `acpi_nhlt_find_endpoint()` and `acpi_nhlt_find_fmtcfg()`.
- Dependencies/integration: depends on Linux ACPI headers plus NHLT struct definitions from ACPICA; config-gated by `CONFIG_ACPI_NHLT`, with search APIs stubbed out when disabled.
- Risks/study notes: this code trusts firmware-provided lengths and counts, so malformed tables can break pointer walks if callers skip validation. The macros explicitly account for optional Windows-only OED config blocks, which is the key layout detail to remember.
