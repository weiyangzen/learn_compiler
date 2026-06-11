# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/retain1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/retain1.s`
Purpose: broad SHF_GNU_RETAIN fixture. Key symbols/config: many discardable vs retained sections distinguished by `R` in flags (`.bss.retain*`, `.data.retain*`, `.text.fnretain1`, local `lsretain*`), plus ordinary `_start`. Integration: tests whether tools preserve retained sections and symbols even when otherwise unused. Risks/study: section flags and naming are the signal; there is a mix of global, local, BSS, data, and text cases.
