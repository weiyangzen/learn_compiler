# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/isys_stream2mmio_global.h

Source group: `group-003322-505030c3cf53`
Grouped report: `Docs/researches/groups/group-003322-505030c3cf53_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/css_2401_system/isys_stream2mmio_global.h`
**Purpose:** global stream2mmio config struct and exported per-instance SID capacities. **Key symbols:** `stream2mmio_cfg_t`, `N_STREAM2MMIO_SID_PROCS`. **Deps/integration:** configuration/state loops use this to size valid SID ranges. **Risks/study notes:** comments document asymmetric capacities across IDs; mismatched assumptions here would corrupt register programming.
