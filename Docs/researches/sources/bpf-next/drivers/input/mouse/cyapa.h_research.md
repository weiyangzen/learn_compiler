# Research: sources/bpf-next/drivers/input/mouse/cyapa.h

Source group: `group-002025-f01c4201f527`
Grouped report: `Docs/researches/groups/group-002025-f01c4201f527_research.md`

## `sources/bpf-next/drivers/input/mouse/cyapa.h`
- Purpose: Shared protocol, state, and ops definitions for the Cypress APA driver family.
- Important symbols/configuration: Generation IDs, SMBus/I2C command encoding macros, Gen3 bootloader/operational register definitions, power-mode constants, PIP protocol constants, `CYAPA_MAX_MT_SLOTS`, `enum cyapa_state`, `enum cyapa_pm_stage`, `struct cyapa_dev_ops`, command-state structs, and the main `struct cyapa`.
- Dependencies: Exposes the internal contract between `cyapa.c` and generation-specific implementation files, including firmware-update hooks, IRQ handlers, power-mode setters, and command/response helpers.
- Integration role: This header is effectively the internal ABI for the whole `cyapatp` composite driver; fields like `ops`, `cmd_states`, `dev_pwr_mode`, geometry, and firmware metadata are populated across multiple translation units.
- Risks/study notes: Many macros directly encode protocol framing and register semantics, so they are part of the wire-level contract. `struct cyapa_dev_ops` is the key abstraction boundary: understanding which responsibilities are common vs per-generation starts there.
