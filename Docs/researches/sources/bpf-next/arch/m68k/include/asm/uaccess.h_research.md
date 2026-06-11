# Research: sources/bpf-next/arch/m68k/include/asm/uaccess.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/uaccess.h`
Purpose: user-memory access implementation for MMU builds. Key symbols: `MOVES` abstraction (`moves` vs `move`), inline `get_user/put_user`, constant-size copy helpers with exception tables, `raw_copy_{to,from}_user`, kernel nofault macros. Integration/risk/study: this is a critical safety boundary; semantics depend on CPU address-space support and on careful fixup-table generation.
