# Research: sources/bpf-next/drivers/net/can/sja1000/Makefile

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/Makefile`
Purpose: Build map for the SJA1000 driver family.

Important symbols/configuration:
- `sja1000.o` is the shared core; board drivers are separate objects selected by Kconfig.

Dependencies:
- Each object binds to its corresponding `CONFIG_CAN_*`.

Integration role:
- Confirms the files in this subset are peripheral board drivers around the generic SJA1000 implementation.

Risks:
- None in isolation; the main point is linkage structure.

Study notes:
- Helpful for separating reusable core vs bus/board glue.
