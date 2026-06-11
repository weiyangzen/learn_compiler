# Research: sources/bpf-next/arch/arm/common/vlock.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/vlock.h`
Purpose: Layout constants for the voting lock structure.

Important symbols/configuration: `VLOCK_OWNER_OFFSET`, `VLOCK_VOTING_OFFSET`, `VLOCK_VOTING_SIZE`, `VLOCK_SIZE`, `VLOCK_OWNER_NONE`, derived from `MAX_CPUS_PER_CLUSTER`.

Dependencies/integration: Shared ABI between C/assembly users, especially `mcpm_head.S` and `vlock.S`.

Risks/study notes: Any change here changes binary layout and must stay synchronized with assembly code and storage sizing.
