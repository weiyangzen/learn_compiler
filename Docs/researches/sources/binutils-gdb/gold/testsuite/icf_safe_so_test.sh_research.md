# Research: sources/binutils-gdb/gold/testsuite/icf_safe_so_test.sh

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_safe_so_test.sh`
Purpose: verifier for shared-object safe ICF. It checks symbol presence and address equality/inequality from nm output, plus uses map-file `Discarded input`/`Memory map` parsing to prove specific folds; integration is arch-conditional validation of visibility-sensitive folding. Risk/study: `grep`-based presence tests can misfire on substrings if symbol names are not unique enough.
