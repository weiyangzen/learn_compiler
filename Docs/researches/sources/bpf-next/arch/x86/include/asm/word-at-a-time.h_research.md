# Research: sources/bpf-next/arch/x86/include/asm/word-at-a-time.h

Source group: `group-000919-b1028af220c3`
Grouped report: `Docs/researches/groups/group-000919-b1028af220c3_research.md`

## `sources/bpf-next/arch/x86/include/asm/word-at-a-time.h`
Purpose: x86 word-at-a-time primitives for fast byte scanning and fault-tolerant unaligned loads. Important symbols: `struct word_at_a_time`, `WORD_AT_A_TIME_CONSTANTS`, zero-byte detection pipeline (`has_zero`, `prep_zero_mask`, `create_zero_mask`, `zero_bytemask`, `find_zero`) with separate 64-bit and 32-bit implementations, and `load_unaligned_zeropad()`. Dependencies: `linux/bitops.h`, `linux/wordpart.h`, and exception-table machinery via `_ASM_EXTABLE_TYPE(..., EX_TYPE_ZEROPAD)`. Integration role: backend for optimized string/memory scanning code that wants branch-light zero-byte detection and safe page-crossing loads from kernel addresses. Risks: bit tricks differ by word size, and `load_unaligned_zeropad()` relies on exception-fixup behavior rather than explicit bounds checks. Study note: the zero-detection algorithm returns intermediate masks in different forms on 32-bit vs 64-bit, so follow the intended helper sequence instead of reusing partial results ad hoc.
