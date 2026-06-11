# Research: sources/bpf-next/arch/arm/lib/ashldi3.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/ashldi3.S`
Implements 64-bit left shift helpers `__ashldi3` and `__aeabi_llsl` using register-pair conventions that differ on little vs big endian builds. It handles shifts crossing the 32-bit lane boundary via `subs r3, r2, #32` plus conditional moves/ORs; role is compiler runtime support for 64-bit arithmetic on 32-bit ARM.
