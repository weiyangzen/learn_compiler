# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_config_reg.h

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_config_reg.h`
- Purpose: fixed MMIO register offsets/sizes for command, event-clear, interrupt-clear, and EQ CI programming.
- Important symbols: `MTHCA_HCR_BASE`, `MTHCA_ECR_BASE`, `MTHCA_CLR_INT_BASE`, `MTHCA_EQ_SET_CI_SIZE`.
- Dependencies: included by command and EQ code for register mapping.
- Integration role: isolates hardware register layout constants from logic.
- Risks: none in this file; all consumers assume these offsets match BAR0 layout for supported HCAs.
- Study notes: Arbel/MemFree paths still mask firmware-provided addresses into BAR windows; these constants remain relevant mainly for Tavor/classic register mapping.
