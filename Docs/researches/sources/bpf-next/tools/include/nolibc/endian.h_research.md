# Research: sources/bpf-next/tools/include/nolibc/endian.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/endian.h`
Purpose: libc-style host/endian conversion macros mapped to kernel byteorder helpers.

Important symbols/configuration: `htobe16`, `htole32`, `be64toh`, etc.

Dependencies/integration: depends on `<asm/byteorder.h>`.

Risks/study notes: pure macro layer; correctness depends on target asm byteorder header.
