# Research: sources/bpf-next/include/linux/atomic/atomic-long.h

Source group: `group-003743-280c4fcde8de`
Grouped report: `Docs/researches/groups/group-003743-280c4fcde8de_research.md`

## `sources/bpf-next/include/linux/atomic/atomic-long.h`
- Purpose: generated type-adaptation layer mapping `atomic_long_t` operations onto either `atomic64_t` or `atomic_t` backends depending on `CONFIG_64BIT`.
- Important symbols/config: `typedef atomic64_t atomic_long_t` on 64-bit and `typedef atomic_t atomic_long_t` otherwise; `ATOMIC_LONG_INIT`, `atomic_long_cond_read_acquire`, and `atomic_long_cond_read_relaxed` are config-dependent aliases.
- Dependencies: uses `<asm/types.h>` plus raw atomic backends (`raw_atomic*` and `raw_atomic64*`); wrappers are `static __always_inline` and preserve naming/ordering symmetry with the base APIs.
- Integration role: gives architecture-neutral kernel code a “machine word sized atomic” API without scattering `#ifdef CONFIG_64BIT` across users.
- Risks/study notes: width changes across architectures, so persisted values, casts, and pointer conversions need care; `raw_atomic_long_try_cmpxchg*()` casts `long *` to `(s64 *)` or `(int *)`, showing the API relies on exact backend width/layout compatibility.
