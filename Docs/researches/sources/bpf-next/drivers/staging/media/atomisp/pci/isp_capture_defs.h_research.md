# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp_capture_defs.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp_capture_defs.h`
Similar to acquisition defs, but for the capture unit: register map, FSM states, command/ack token IDs and bit slices, MIPI data-type IDs, and capture-state constants. It is the specification header backing MMIO programming and protocol parsing for captured streams. Risks: the file contains commented-out alternative bit definitions and dense macro arithmetic, so changes require careful cross-checking.
