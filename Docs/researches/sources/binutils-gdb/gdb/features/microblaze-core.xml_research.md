# Research: sources/binutils-gdb/gdb/features/microblaze-core.xml

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/microblaze-core.xml`
Defines the MicroBlaze architectural core register schema with 32 GPRs, PC/status/exception registers, PVRs, and TLB-related registers. Important details are explicit `regnum="0"` on `r0` and `code_ptr` typing on `rpc`. It integrates as the main reusable XML fragment for MicroBlaze targets; study note is that the feature includes many system registers, so “core” here is broader than just user-visible GPR state.
