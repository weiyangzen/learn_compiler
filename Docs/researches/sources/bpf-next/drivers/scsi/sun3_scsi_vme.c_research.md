# Research: sources/bpf-next/drivers/scsi/sun3_scsi_vme.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sun3_scsi_vme.c`
Purpose: thin variant wrapper that builds the VME flavor of the Sun3 NCR5380 driver by defining `SUN3_SCSI_VME` and reusing `sun3_scsi.c`.

Important symbols/configuration: no logic of its own beyond `#define SUN3_SCSI_VME`; all behavior is selected by `#ifdef SUN3_SCSI_VME` branches in the included source.

Dependencies/integration: compilation-time inclusion means this file shares all runtime integration and risks of `sun3_scsi.c`, but selects VME register mapping, VME DVMA setup, different platform naming, and VME-specific probe heuristics.

Risks: because this is include-based code generation, changes in `sun3_scsi.c` affect both modules; symbol/static-state sharing assumptions must remain valid for separate translation units.

Study notes: treat this as a build-time configuration selector, not an independent driver implementation.
