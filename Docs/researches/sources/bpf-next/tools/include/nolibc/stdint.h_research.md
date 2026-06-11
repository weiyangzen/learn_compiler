# Research: sources/bpf-next/tools/include/nolibc/stdint.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/stdint.h`
Purpose: fixed-width integer types and limits for nolibc.

Important symbols/configuration: all standard `int*_t`, `uint*_t`, fast/least/max types, and macro limits like `INT64_MAX`, `SIZE_MAX`, `UINTPTR_MAX`.

Dependencies/integration: base type layer used by almost every nolibc header.

Risks/study notes: definitions assume `long` is pointer-sized and `long long` is 64-bit. Good file to inspect when reasoning about cross-arch integer formatting/scanning.
