# Research: sources/bpf-next/arch/sparc/include/asm/kgdb.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/kgdb.h`
- Purpose: SPARC KGDB architecture contract.
- Key symbols/config: architecture-dependent `BUFMAX`, `enum regnames` register numbering for GDB packets, `NUMREGBYTES`, `kgdb_trap()`, `arch_kgdb_breakpoint()`, `BREAK_INSTR_SIZE`, and `CACHE_FLUSH_IS_SAFE`.
- Dependencies/integration: trap handlers and KGDB packet code use this to marshal registers in the right order for GDB.
- Risks/study notes: register numbering differs substantially between sparc32 and sparc64; any mismatch breaks remote debugging.
