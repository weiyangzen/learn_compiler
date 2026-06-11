# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.h

Source group: `group-001449-0f7a1e675dc7`
Grouped report: `Docs/researches/groups/group-001449-0f7a1e675dc7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.h`
- Purpose: defines the DCN3.1.5 field inventory override and exports the register table.
- Important symbols/configuration: `DMUB_DCN315_FIELDS()` mostly mirrors DCN31 but switches interrupt fields to `DMCUB_GPINT2_INT_EN` / `DMCUB_GPINT2_INT_ACK`; no function overrides are declared.
- Dependencies/integration/risk/study notes: depends on `dmub_dcn31.h` for base types and function prototypes. Study note: this file is the clearest evidence that 3.1.5 differs mainly in GPINT interrupt wiring, not in the broader mailbox/window model.
