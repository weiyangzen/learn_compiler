# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx.h

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx.h`
- Purpose: shared core header for the older AIC7xxx family, included here because the AIC79xx stack reuses the same architectural patterns: SCB layout, target negotiation structures, EEPROM config format, chip feature/bug flags, and common core APIs.
- Important symbols: SCB access macros (`SCB_GET_TARGET`, `SCB_GET_CHANNEL`, `SCB_GET_LUN`), queue limits (`AHC_MAX_QUEUE`, `AHC_SCB_MAX_ALLOC`), `struct hardware_scb`, `struct scb`, `struct scb_data`, `struct seeprom_config`, `struct ahc_transinfo`, `struct ahc_initiator_tinfo`, `struct ahc_tmode_tstate`, and `struct ahc_softc`.
- Configuration content: rich enums for chip features, silicon bugs, runtime flags, negotiation modes, and queueing algorithms; these define most of the driver’s internal state machine vocabulary.
- Dependencies: pulls register definitions from `aic7xxx_reg.h` and declares many core interfaces for PCI setup, SCB management, reset/recovery, negotiation, and debug.
- Integration role: this is the conceptual template for the AIC79xx core. Even though names differ (`ahc_*` here vs `ahd_*` in the visible AIC79xx files), the same abstractions appear: hardware SCBs, DMA SG lists, EEPROM config, negotiation state, and queue control.
- Risks: the header is dense and mixes ABI-relevant hardware layout with policy/state flags; any layout change in `struct hardware_scb` or SG descriptors would affect DMA protocol with the sequencer.
- Study notes: start with `struct hardware_scb`, `struct scb`, `struct seeprom_config`, and `struct ahc_softc`; those explain most later driver code patterns.
