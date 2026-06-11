# Research: sources/bpf-next/arch/alpha/include/uapi/asm/a.out.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/uapi/asm/a.out.h`
Purpose: Alpha/OSF1 ECOFF `a.out` userspace ABI structures and helper macros. Key symbols: `filehdr`, `aouthdr`, `scnhdr`, `exec`, `N_TXTOFF()`. Depends on fixed-size Linux integer types. Role: user ABI for old executable/debug formats. Risks/study: layout and macro semantics are legacy ABI, not generic Linux `a.out`.
