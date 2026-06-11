# Research: sources/binutils-gdb/gdb/features/rs6000/power-htm-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-core.xml`
Checkpointed POWER core condition/control state for HTM in 32-bit-width style: `cr0`-`cr31`, `ccr`, `cxer`, `clr`, `cctr`. It supplements checkpointed GPR/FPR state elsewhere. Study note: despite the `cr*` naming, these are separate saved values, not the live `cr` register fields from the normal core feature.
