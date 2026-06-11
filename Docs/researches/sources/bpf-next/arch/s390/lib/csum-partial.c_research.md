# Research: sources/bpf-next/arch/s390/lib/csum-partial.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/csum-partial.c`
- Purpose: optimized checksum and checksum+copy routines for s390, with vector acceleration when available.
- Important symbols: internal `csum_copy()` selects between scalar `cksm()` and vector path; exported APIs are `csum_partial()` and `csum_partial_copy_nocheck()`.
- Dependencies: s390 FPU/vector APIs (`kernel_fpu_begin/end`, `fpu_v*` helpers), `cpu_has_vx()`, and generic export infrastructure.
- Integration role: supplies architecture-specific implementations used by networking and other checksum consumers.
- Risks: vector path assumes careful chunking and explicit register save/restore around kernel FPU use. The fallback path calls `cksm(dst, ...)`, so when `copy == false` `dst` is actually `NULL` in the caller; from context, the intended data operand is effectively `src`, so correctness depends on `cksm()` semantics and the current code shape deserves scrutiny.
- Study notes: the vector code reduces four partial checksum lanes (`v16`-`v19`) and handles tail bytes with `vll`/`vstl`; this is classic “bulk loop + tail + reduction” architecture code.
