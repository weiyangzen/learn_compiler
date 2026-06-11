# Research: sources/bpf-next/arch/mips/dec/wbflush.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/wbflush.c`
Purpose: selects the correct write-buffer flush primitive per DEC machine. Key symbols: `__wbflush`, `wbflush_setup()`, `wbflush_kn01()`, `wbflush_kn210()`, `wbflush_mips()`. Dependencies/integration: machine selection depends on `mips_machtype`; exported `__wbflush` backs generic MIPS `wbflush()`/barrier behavior. Risks/study: implementations are raw assembly tied to specific coprocessor behavior or uncached reads, so wrong machine classification would break ordering semantics.
