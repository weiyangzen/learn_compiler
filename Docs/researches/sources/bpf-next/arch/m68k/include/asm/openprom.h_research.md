# Research: sources/bpf-next/arch/m68k/include/asm/openprom.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/openprom.h`
Purpose: PROM/OpenBoot ABI structs and constants, reused under m68k Sun3/Sun3x. Key symbols: `linux_romvec`, `linux_nodeops`, bootarg/memory/device structs, PROM node/register/range layouts. Integration/risk/study: structure layout is ABI-critical and large; naming still reflects SPARC heritage, but the integration role here is firmware interoperability.
