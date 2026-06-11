# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/link-order.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/link-order.s`
Purpose: IA-64 procedure-ordering fixture with explicit unwind/prologue directives. Key symbols/config: global/proc `foo#` with label `foo:`, `.prologue`, `.vframe`, `.body`, `.restore`, and `br.ret.sptk.many`. Integration: tests symbol/link-order and IA-64 procedure metadata handling. Risks/study: unusual `foo#` naming and IA-64 syntax make this a parser edge case.
