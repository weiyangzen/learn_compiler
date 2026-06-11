# Research: sources/binutils-gdb/gas/testsuite/gas/frv/allinsn.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/allinsn.s`
Purpose: very large FR-V positive instruction inventory covering integer, FP, media, condition-code, branch, load/store, cache/TLB, control, and system-register instructions. Symbols/config: `foodata`, `footext`, one `.global` anchor per mnemonic, and extensive use of `icc0`, `fcc0`, `cc0`, `psr`, `cpr0`, `fr0`. Dependencies/integration: drives the FR-V backend’s operand typing, conditional-form parsing, coprocessor/media encodings, and special register namespaces. Risks/study: many zero-body instructions are present only to assert syntax acceptance; link/runtime semantics are secondary.
