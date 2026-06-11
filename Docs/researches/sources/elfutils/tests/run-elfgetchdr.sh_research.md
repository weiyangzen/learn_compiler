# Research: sources/elfutils/tests/run-elfgetchdr.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-elfgetchdr.sh`
- Purpose/integration: golden-output regression for `elf_getchdr`-style metadata over GNU and ELF gABI compressed sections on 32/64-bit, little-/big-endian test files. It checks which sections are compressed and, for gABI, exact `ch_type`, `ch_size`, and `ch_addralign`.
- Risks/study notes: exact section numbering matters. This is header/metadata coverage; raw decompressed payload validation is delegated elsewhere.
