# Research: sources/bpf-next/arch/powerpc/platforms/pseries/papr-rtas-common.h

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-rtas-common.h`
- Purpose: shared declarations and sequence-status constants for the common RTAS blob framework.
- Important symbols/config: `RTAS_SEQ_COMPLETE`, `RTAS_SEQ_MORE_DATA`, `RTAS_SEQ_START_OVER`, `struct papr_rtas_blob`, `struct papr_rtas_sequence`, and exported helper prototypes.
- Dependencies: basic Linux types plus `struct file_operations`/`struct file` users in includers.
- Integration role: contract layer between feature-specific PAPR RTAS drivers and `papr-rtas-common.c`.
- Risks: callers must obey the callback contract precisely, especially around `seq->error`, `begin/end` lifetime rules, and `work()` returning `NULL` only when done or failed.
- Study notes: comments document the intended retry/error semantics clearly; the abstraction is sequence-oriented rather than RTAS-call-specific.
