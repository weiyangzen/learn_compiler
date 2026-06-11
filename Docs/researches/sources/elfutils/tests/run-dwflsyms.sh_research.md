# Research: sources/elfutils/tests/run-dwflsyms.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-dwflsyms.sh`
- Purpose/integration: major golden-output harness for symbol enumeration/relocation APIs in libdwfl. It builds expected tables inline for symtab, dynsym, and minsym cases; covers separate debug files, prelinked and relocated binaries, PPC64 function descriptors (`.opd`), kernel modules, and a core file.
- Risks/study notes: maintenance-heavy and exact-text coupled, but it is one of the most important ABI-facing tests in this subset. The use of `sed` to rewrite base addresses shows it is checking relocation semantics, not just raw symbol dumps.
