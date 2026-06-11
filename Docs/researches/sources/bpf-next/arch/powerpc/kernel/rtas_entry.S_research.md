# Research: sources/bpf-next/arch/powerpc/kernel/rtas_entry.S

Source group: `group-000824-bfc53f0098eb`
Grouped report: `Docs/researches/groups/group-000824-bfc53f0098eb_research.md`

## `sources/bpf-next/arch/powerpc/kernel/rtas_entry.S`
- Purpose: low-level real-mode entry/return path for invoking firmware RTAS from C.
- Important symbols: `_GLOBAL(enter_rtas)` on both PPC32 and PPC64; PPC64 also exposes `__enter_rtas` and `rtas_return_loc`; code saves volatile machine state, switches to RTAS-required real-mode context, jumps via SRR0/SRR1, then restores kernel state.
- Dependencies: `struct rtas` layout offsets, PACA/thread fields, exception macros, MMU/MSR semantics, and the C-side `enter_rtas(__pa(args))` contract from `rtas.c`.
- Integration role: this is the ABI boundary between kernel RTAS marshaling (`struct rtas_args`) and firmware execution.
- Risks: correctness depends on exact register-save sets, MSR construction, endian fixups, and physical addressing; PPC64 comments note RTAS may clobber upper register halves, making save/restore scope critical; tracing and lock assertions in `rtas.c` assume this path preserves the intended call invariants.
- Study notes: pair with `do_enter_rtas()` in `rtas.c`; PPC64 explicitly keeps `MSR_RI` semantics in mind for NMI/MCE survivability and stores transient state in PACA because RTAS clobbers stack/MSR.
