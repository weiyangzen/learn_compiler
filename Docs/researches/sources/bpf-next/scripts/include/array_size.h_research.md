# Research: sources/bpf-next/scripts/include/array_size.h

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/include/array_size.h`
- Purpose: tiny host-side helper defining `ARRAY_SIZE(arr)`.
- Important symbol: `#define ARRAY_SIZE(arr) (sizeof(arr) / sizeof((arr)[0]))`.
- Integration role: shared by scripts/host utilities that need a kernel-like array-length macro without pulling larger headers.
- Risks/study notes: unlike the full kernel macro, this version does not guard against pointers masquerading as arrays.
