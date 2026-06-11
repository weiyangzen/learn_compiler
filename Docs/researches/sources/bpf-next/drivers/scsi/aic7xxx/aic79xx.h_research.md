# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx.h

Source group: `group-003172-b3b13674a588`
Grouped report: `Docs/researches/groups/group-003172-b3b13674a588_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx.h`
Purpose: large shared core header for the `aic79xx` family, defining hardware-facing SCB layout, controller state, feature/bug flags, negotiation state, EEPROM/VPD formats, and OS-neutral driver interfaces.

Important symbols/configuration: chip/feature/bug enums (`ahd_chip`, `ahd_feature`, `ahd_bug`, `ahd_flag`); ABI-critical `struct hardware_scb`; software `struct scb`/`struct scb_data`; target-mode state types; negotiation structures (`ahd_transinfo`, `ahd_initiator_tinfo`); `struct seeprom_config`/`struct vpd_config`; top-level `struct ahd_softc`.

Dependencies: generated register definitions from `aic79xx_reg.h`, busdma and BSD-style queue/list macros, platform-specific forward declarations, and optional target-mode build gates.

Integration role: this header is the contract between sequencer firmware, generic core logic, and OS-specific front-ends. Its field layouts, constants, and helper macros determine memory shared with hardware and most controller policy state.

Risks: many structures are ABI-sensitive to firmware/hardware layout, especially `hardware_scb`, SG segment encoding, and EEPROM formats. Numerous bit-packed flags and reused fields mean small changes can break both runtime behavior and on-card DMA protocols.

Study notes: start with `struct hardware_scb`, then `struct scb`, then `struct ahd_softc`. The comments around residual SG handling are especially valuable because they explain how sequencer-visible state is interpreted on completion.
