# Research: sources/elfutils/tests/asm-tst6.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/asm-tst6.c`
- Purpose: stress-tests section-group creation at scale (22,000 groups), each with data and debug-like sections plus a signature symbol.
- Important symbols: `asm_newscngrp`, `asm_newscn_ingrp`, `asm_scngrp_newsignature`, `asm_newsym`.
- Dependencies: `libasm`, `elflint`, i386 backend.
- Integration role: regression coverage for COMDAT/group machinery, signature symbols, and grouped section emission.
- Risks: again relies on `elflint` as the oracle; large generated objects may be slow/heavy.
- Study notes: the two-section-per-group pattern is deliberate: one allocated `.data`, one unallocated `.stab`.
