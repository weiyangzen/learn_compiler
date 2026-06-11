# Research: sources/bpf-next/arch/alpha/include/asm/socket.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/socket.h`
Purpose: Alpha-specific socket flag override. Key symbols: `SOCK_NONBLOCK 0x40000000`. Role: avoids collision with Alpha `O_NONBLOCK` bit assignments. Risks/study: user ABI detail; mismatched headers would break socket-type flags.
