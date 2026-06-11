# Research: sources/bpf-next/include/asm-generic/bitops/lock.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bitops/lock.h`
- Purpose: generic implementations for lock-oriented atomic bit operations.
- Key symbols: `arch_test_and_set_bit_lock`, `arch_clear_bit_unlock`, `arch___clear_bit_unlock`, fallback `arch_xor_unlock_is_negative_byte`.
- Dependencies/integration: relies on `raw_atomic_long_*`, `READ_ONCE`, `BIT_MASK`, `BIT_WORD`, then includes instrumented wrappers to publish final APIs.
- Risks/study notes: fast-path `READ_ONCE(*p) & mask` avoids unnecessary atomics but is only a precheck; unlock variants encode memory-order guarantees that arch overrides must preserve.
