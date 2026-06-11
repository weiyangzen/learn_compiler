# Research: sources/bpf-next/tools/include/linux/bitops.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/linux/bitops.h`
- Main tools-side bitops entry point. It defines size/count macros, exposes `__set_bit`/`test_bit` wrappers around generic helpers, includes the asm-generic bitops stack, and adds convenience iteration/macros like `for_each_set_bit`.
- Important symbols: `BITS_TO_LONGS`, `hweight_long()`, `fls_long()`, `rol32()`, and `sign_extend64()`.
- Integration role: foundational header for most low-level copied kernel code in tools.
