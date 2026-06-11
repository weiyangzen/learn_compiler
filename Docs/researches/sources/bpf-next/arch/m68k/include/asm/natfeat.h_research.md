# Research: sources/bpf-next/arch/m68k/include/asm/natfeat.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/natfeat.h`
Purpose: ARAnyM Native Features API surface. Key symbols: `nf_get_id()`, `nf_call()`, `nf_init()/nf_shutdown()`, `nfprint()`. Integration/risk/study: simple ABI declaration header; varargs and `long`-sized calling convention make host/guest ABI assumptions important.
