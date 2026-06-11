# Research: sources/bpf-next/arch/arm/common/vlock.S

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/vlock.S`
Purpose: Assembly implementation of a simple “voting lock” used for first-man coordination in MCPM cluster setup/teardown.

Important symbols/configuration: Exported `vlock_trylock` and `vlock_unlock`; per-CPU voting bytes and owner byte offsets are defined in `vlock.h`. Uses `wfe/sev` plus minimal barriers, assuming strongly ordered/device memory for the lock structure.

Dependencies/integration: Used by `mcpm_head.S` during MMU-off/early-boot cluster coordination.

Risks/study notes: Memory-type assumptions are critical; the comment explicitly says the implementation omits barriers that would be required for normal cacheable memory. Not a general-purpose spinlock.
