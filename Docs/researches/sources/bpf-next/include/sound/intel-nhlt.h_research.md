# Research: sources/bpf-next/include/sound/intel-nhlt.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/intel-nhlt.h`
- Data structures and helper prototypes for Intel NHLT ACPI table parsing.
- Important symbols: packed `wav_fmt*`, `nhlt_*` endpoint/table/config structs, device/link enums, DMIC geometry constants, and helpers like `intel_nhlt_get_endpoint_blob`.
- Dependencies: ACPI headers and `CONFIG_SND_INTEL_NHLT`.
- Integration role: supplies topology/config blobs for DMIC/SSP/HDA audio devices on Intel platforms.
- Risks/study notes: all table structs are `__packed`, so any code walking them must be strict about byte layout; disabled-config stubs return innocuous defaults or `NULL`.
