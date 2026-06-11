# Research: sources/bpf-next/arch/arm/common/mcpm_head.S

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/common/mcpm_head.S`
Purpose: Physical CPU re-entry trampoline for MCPM with MMU off, handling early wake-up pokes, first-man cluster setup arbitration, state publication, and dispatch to CPU entry vectors.

Important symbols/configuration: Entry point `mcpm_entry_point`; debug macro `pr_dbg`; uses `first_man_locks`, `mcpm_entry_vectors`, `mcpm_entry_early_pokes`, and `mcpm_power_up_setup_phys` in `.bss`. It writes MCPM sync bytes directly and uses `vlock_trylock/vlock_unlock`.

Dependencies/integration: Hard ABI coupling to `asm/mcpm.h`, `vlock.h`, and the layout constants for `mcpm_sync`. Called after low-level reset/power-up paths and before normal C runtime resumes.

Risks/study notes: This is MMU-off, position-independent assembly; all offsets and barriers matter. The `.if MCPM_SYNC_CLUSTER_CPUS` assert guards struct layout expectations. Any change to `struct mcpm_sync_struct` or cacheline alignment rules must be reflected here.
