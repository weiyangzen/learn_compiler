# Research: sources/bpf-next/include/asm-generic/futex.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/futex.h`
- Purpose: UP/local fallback implementations for futex atomic ops in userspace memory.
- Key symbols/config: macro aliases to `_local` variants when `!CONFIG_SMP`; `futex_atomic_op_inuser_local()`, `futex_atomic_cmpxchg_inatomic_local()`.
- Dependencies/integration: uses `preempt_disable()`, `get_user`, `put_user`, futex op constants, and errno values.
- Risks/study notes: only safe as “atomic” on uniprocessor/preemption-excluded assumptions; faults return `-EFAULT`, unsupported ops return `-ENOSYS`, and contention-based `-EAGAIN` is documented but not produced here.
