# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-spe.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-spe.c`
Purpose: SPE regset support for embedded PowerPC signal/ptrace access.

Important symbols/configuration: `evr_active()` uses `used_spe`; `evr_get()`/`evr_set()` marshal 32 EVRs plus `acc` and `spefscr`; `BUILD_BUG_ON()` enforces `acc`/`spefscr` adjacency in `thread_struct`.

Dependencies/integration: exposed as `REGSET_SPE` in `ptrace-view.c`; depends on `flush_spe_to_thread()` and SPE-specific thread fields.

Risks: ABI depends on exact thread field layout; partial writes use `user_regset_copyin()` ranges and need the structure offsets to remain stable.

Study notes: another example of regset code encoding a userspace layout that is not identical to the in-kernel structure.
