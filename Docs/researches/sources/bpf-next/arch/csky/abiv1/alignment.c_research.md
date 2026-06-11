# Research: sources/bpf-next/arch/csky/abiv1/alignment.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/alignment.c`
- Purpose: software fixup handler for unaligned halfword/word loads and stores on ABI v1 CPUs.
- Key symbols: `csky_alignment()`, helpers `ldb_asm/stb_asm/ldh_c/sth_c/ldw_c/stw_c`, sysctl table `alignment_tbl`.
- Dependencies/integration: decodes trapped 16-bit opcodes from `pt_regs`, uses exception-table protected byte accesses, calls `fixup_exception()` for kernel faults and `force_sig_fault(SIGBUS)` for user faults.
- Risks: opcode decoding is very specific; only handles selected instructions; direct kernel instruction fetch and register indexing are brittle low-level code.
- Study notes: this file blends emulation, fault recovery, and runtime controls/counters.
