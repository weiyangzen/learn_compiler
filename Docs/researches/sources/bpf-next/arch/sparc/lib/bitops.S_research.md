# Research: sources/bpf-next/arch/sparc/lib/bitops.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/bitops.S`
sparc64 atomic bit operations implemented with `casx` loops and backoff. Important exported symbols are `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`, `set_bit`, `clear_bit`, and `change_bit`; bit selection is done by `nr >> 6` and `1 << (nr & 63)`. Integration is low-level bitmap/locking support; risk is entirely in CAS retry correctness and address computation.
