# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t02_mova.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t02_mova.s`
Purpose: H8SX golden-encoding regression for `mova` addressing calculations over many operand/address-size combinations. Symbols/config: `.h8300sx`; tests `.b/.w/.l` source-size tags, `.c/.l` result/address variants, direct/indexed/indirect/absolute address sources, and expected hex comments on every line. Dependencies/integration: validates specialized address-computation encodings and operand grammar. Risks/study: naming is dense; the study path is to map suffix pairs to the commented bytes.
