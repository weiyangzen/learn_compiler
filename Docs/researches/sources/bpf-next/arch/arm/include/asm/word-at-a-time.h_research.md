# Research: sources/bpf-next/arch/arm/include/asm/word-at-a-time.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/word-at-a-time.h`
Purpose: efficient zero-byte scanning helpers and optional fault-tolerant unaligned word load. Key symbols/config: little-endian `word_at_a_time` constants and helpers (`has_zero`, `create_zero_mask`, `find_zero`), BE fallback to generic, and `load_unaligned_zeropad()` under `CONFIG_DCACHE_WORD_ACCESS`. Dependencies/integration: used by string/search primitives and path parsing. Risks/study notes: the unaligned load path uses extable fixups to zero-pad cross-page faults, which is a subtle but important kernel-safety optimization.
