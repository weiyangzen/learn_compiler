# Research: sources/elfutils/tests/run-dwelfgnucompressed.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-dwelfgnucompressed.sh`
- Purpose/integration: validates detection of GNU-style compressed sections in 32/64-bit little- and big-endian test files. It compares section index and stored compressed size as reported by the `dwelfgnucompressed` helper binary.
- Risks/study notes: only GNU compression is covered here; ELF gABI compression is tested elsewhere. Expectations are exact and section-index sensitive.
