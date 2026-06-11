# Research: sources/bpf-next/tools/include/linux/unaligned.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/unaligned.h`
Purpose: generic unaligned load/store helpers with endian-specific wrappers and 24/48-bit helpers.

Important symbols/configuration: `get_unaligned`, `put_unaligned`, `{get,put}_unaligned_{le,be}{16,24,32,48,64}`.

Dependencies/integration: depends on `<vdso/unaligned.h>` plus endian conversion macros from surrounding headers.

Risks/study notes: 24/48-bit helpers are hand-rolled and byte-order explicit; useful when reviewing wire-format parsing in BPF/perf tools.
