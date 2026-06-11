# Research: sources/bpf-next/include/asm-generic/cmpxchg-local.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/cmpxchg-local.h`
- Purpose: local (interrupt-disabled) compare-exchange fallbacks for UP or CPU-local atomicity.
- Key symbols: `__generic_cmpxchg_local()`, `__generic_cmpxchg64_local()`, extern `wrong_size_cmpxchg()`.
- Dependencies/integration: uses `raw_local_irq_save/restore` and raw typed loads/stores across sizes 1/2/4/8.
- Risks/study notes: provides no SMP safety; size validation is partly runtime and can trap via `wrong_size_cmpxchg()`.
