# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/cna.h

Source group: `group-002421-b4a61ee73c9e`
Grouped report: `Docs/researches/groups/group-002421-b4a61ee73c9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/cna.h`
- Purpose: small shared CNA header providing generic includes, firmware filenames, a common FSM fault macro, and a few top-level constants.
- Important symbols/configuration:
  - `bfa_sm_fault(__event)` logs state-machine assertion failures with file/line/event.
  - Firmware image names: `CNA_FW_FILE_CT`, `CNA_FW_FILE_CT2`.
  - `FC_SYMNAME_MAX` constant and exported `bfa_version[]`.
- Dependencies:
  - Pulls core Linux kernel/PCI/timer/interrupt headers used widely by this driver family.
- Integration role:
  - Acts as a thin common layer included by both BNA core and Linux glue files.
  - The firmware filename constants are consumed by module metadata and firmware-loading code.
- Risks:
  - Minimal by itself; the main operational effect is that FSM faults are logging-only here, not hard assertions.
- Study notes:
  - This file is mostly contextual scaffolding; its main value is showing shared firmware naming and diagnostic conventions.
