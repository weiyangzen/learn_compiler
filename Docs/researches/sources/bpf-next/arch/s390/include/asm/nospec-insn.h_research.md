# Research: sources/bpf-next/arch/s390/include/asm/nospec-insn.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/nospec-insn.h`
Assembler macros implementing expoline thunks and annotation of indirect branches. Under `CC_USING_EXPOLINE`, it creates COMDAT thunk bodies or extern declarations, decodes register operands into specific thunk targets, and records branch sites in `.s390_indirect_branches`; otherwise `BR_EX`/`BASR_EX` fall back to raw branch instructions. Integration is with compiler-generated no-spec patterns and external thunk export; the main study risk is macro complexity around register decoding and the exact emitted sections/symbol visibility.
