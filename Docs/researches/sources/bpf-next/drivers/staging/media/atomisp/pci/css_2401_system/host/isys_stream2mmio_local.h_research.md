# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio_local.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio_local.h`
**Purpose:** local state structs for stream2mmio controller/SID registers. **Key symbols:** `stream2mmio_sid_state_t`, `stream2mmio_state_t`. **Deps/integration:** supports diagnostics and command/state capture. **Risks/study notes:** state arrays are fixed to `N_STREAM2MMIO_SID_ID`, so consumers must use the per-instance exported count when iterating valid entries.
