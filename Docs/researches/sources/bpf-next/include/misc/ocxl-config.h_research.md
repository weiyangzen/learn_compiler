# Research: sources/bpf-next/include/misc/ocxl-config.h

Source group: `group-003829-344f80096a55`
Grouped report: `Docs/researches/groups/group-003829-344f80096a55_research.md`

## `sources/bpf-next/include/misc/ocxl-config.h`
- Purpose: constant table for parsing OpenCAPI configuration space and DVSEC capability layouts.
- Important symbols: offsets and IDs such as `OCXL_EXT_CAP_ID_DVSEC`, `OCXL_DVSEC_TL_ID`, `OCXL_DVSEC_FUNC_ID`, `OCXL_DVSEC_AFU_INFO_ID`, `OCXL_DVSEC_AFU_CTRL_ID`, and vendor block offsets.
- Integration role: shared source of truth for config-space field locations consumed by OCXL discovery/setup code.
- Risks: pure numeric definitions, so correctness depends entirely on matching spec revision; any hardware/spec drift would silently corrupt config parsing.
- Study notes: pair this with `ocxl.h` to see how these offsets feed higher-level AFU/function setup.
