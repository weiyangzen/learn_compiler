# Research: sources/bpf-next/include/asm-generic/bitops/atomic.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/atomic.h`
- Purpose: generic atomic bit operations implemented via atomic-long fetch/or/andnot/xor primitives.
- Important symbols: `arch_set_bit`, `arch_clear_bit`, `arch_change_bit`, and test-and-* variants, plus inclusion of instrumented wrappers.
- Dependencies/integration: depends on `linux/atomic.h`, barrier helpers, and bit-addressing macros like `BIT_WORD`/`BIT_MASK`. It supplies the architecture backend when no custom asm bitops exist.
- Risks/study notes: these operate on `unsigned long` storage treated as `atomic_long_t`, so alignment/type expectations matter. Ordering semantics come from the underlying raw atomic ops.
