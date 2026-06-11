# Research: sources/bpf-next/tools/include/asm-generic/bitops/non-atomic.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm-generic/bitops/non-atomic.h`
- Non-atomic bit manipulation primitives for plain memory. It provides `___set_bit`, `___clear_bit`, `___change_bit`, the non-atomic test-and-* variants, and `_test_bit`.
- Important dependency: uses `BIT_MASK`, `BIT_WORD`, and `BITS_PER_LONG` from the tools `linux/bits.h` stack.
- Risk/study note: comments repeatedly warn these operations can race and be reordered; callers need external locking.
