# Research: sources/bpf-next/tools/include/asm-generic/atomic-gcc.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/atomic-gcc.h`
- Generic fallback atomic implementation for tools builds using GCC builtins. It provides `atomic_read/set/inc/dec_and_test`, `atomic_cmpxchg`, and bit test/set/clear helpers when arch-specific headers are not selected.
- Important symbols: `ATOMIC_INIT`, `cmpxchg`, `test_and_set_bit()`, and `test_and_clear_bit()`. Dependencies are `<linux/compiler.h>`, `<linux/types.h>`, and `<linux/bitops.h>`.
- Risks/study notes: ordering semantics come from `__sync_*` builtins, not the full kernel atomic API surface. This header is foundational for tools code that reuses kernel-style atomics outside the kernel.
