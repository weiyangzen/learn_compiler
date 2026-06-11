# Research: sources/bpf-next/tools/lib/api/fd/array.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/fd/array.h`
- Purpose: public structure and API declarations for `fdarray`.
- Important symbols: `struct fdarray`, nested `priv` union/flags, `enum fdarray_flags`, helper `fdarray__available_entries()`.
- Dependencies: forward-declared `struct pollfd`, `<stdio.h>`.
- Integration role: header consumed by tools using libapi FD management.
- Risks: comment explicitly forbids external replacement of `priv`; callers must respect allocation ownership and the fact that arrays may reallocate.
- Study notes: `fdarray_flag__nonfilterable` changes `filter()` counting semantics without preventing event zeroing.
