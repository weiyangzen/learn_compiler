# Research: sources/bpf-next/tools/testing/shared/linux/xarray.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/xarray.h`
Purpose: shim include for kernel `xarray.h` with generated map-shift config first. Important symbols/config: includes `"generated/map-shift.h"` before kernel header. Dependencies/integration: lets the same kernel xarray code be built with varying `XA_CHUNK_SHIFT`. Risks/study notes: generated config is part of the test surface.
