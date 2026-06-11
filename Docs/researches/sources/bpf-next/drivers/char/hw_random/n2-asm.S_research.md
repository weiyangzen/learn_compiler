# Research: sources/bpf-next/drivers/char/hw_random/n2-asm.S

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hw_random/n2-asm.S`
- Purpose: SPARC Niagara2 assembler stubs wrapping Sun4v hypervisor RNG fast traps.
- Important symbols: entry points `sun4v_rng_get_diag_ctl`, `sun4v_rng_ctl_read_v1/v2`, `sun4v_rng_ctl_write_v1/v2`, `sun4v_rng_data_read_diag_v1/v2`, `sun4v_rng_data_read`; fast trap IDs from `asm/hypervisor.h`.
- Dependencies: SPARC sun4v hypervisor ABI and the companion C-side `n2rng.h`/driver logic.
- Integration role: Provides ABI-accurate low-level trap wrappers that store returned register values into caller-provided memory without exposing trap details to C.
- Risks: Extremely ABI-sensitive to register conventions and hypervisor call versions; v1/v2 entry points differ in argument packing and stored outputs.
- Study notes: All routines are thin wrappers around `ta HV_FAST_TRAP`, so correctness mostly lives in calling convention adherence.
