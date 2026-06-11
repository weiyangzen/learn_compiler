# Research: sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-2.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/alpha/elf-tls-2.s`
Purpose: negative/edge TLS pairing test for Alpha lituse bookkeeping. Important symbols/config: mixed `!lituse_tlsgd`, `!lituse_tlsldm`, `!lituse_jsr`, repeated numeric tags, duplicate/nonmatching `!tlsgd` and `!tlsldm` loads. Dependencies: assembler consistency checks between tagged literal loads and subsequent `jsr` uses. Integration role: exercises error detection or corner-case acceptance around TLS relocation tag matching. Risks/study: repeated tag numbers intentionally create ambiguity; compare with `elf-tls-1.s` to see valid sequencing.
