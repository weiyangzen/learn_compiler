# Research: sources/bpf-next/tools/include/asm/bug.h

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/include/asm/bug.h`
- Lightweight warning/assertion macros for tools. It implements `WARN`, `WARN_ON`, `WARN_ON_ONCE`, and `WARN_ONCE` by printing to `stderr`.
- Integration role: diagnostic surface for copied kernel-style code that expects these macros.
- Risk/study note: unlike kernel WARN, this has no stack dump or rate-limited infrastructure.
