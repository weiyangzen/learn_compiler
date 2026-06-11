# Research: sources/bpf-next/tools/include/nolibc/byteswap.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/byteswap.h`
Purpose: expose libc-style byte-swap names in nolibc.

Important symbols/configuration: `bswap_16/32/64` macros mapped to kernel `__swab*`.

Dependencies/integration: includes `nolibc.h` first to pull global symbols, then `<linux/swab.h>`.

Risks/study notes: this is a thin API-translation shim, not an implementation file.
