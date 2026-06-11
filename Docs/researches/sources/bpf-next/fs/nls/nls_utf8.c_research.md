# Research: sources/bpf-next/fs/nls/nls_utf8.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_utf8.c`
Implements the `utf8` NLS module using core helpers `utf32_to_utf8()` and `utf8_to_utf32()`, with an `identity[256]` array for trivial byte upper/lower tables. Purpose is to let UTF-8 participate in the same NLS framework as legacy charsets. Integration is simple: init fills `identity[i] = i`, then registers `table`; encode/decode callbacks translate between `wchar_t` and UTF-8 byte sequences. Risks/study notes: invalid conversions write `'?'` and return `-EINVAL`, so callers get lossy fallback bytes; case tables intentionally do no UTF-8 case conversion and only satisfy the NLS table interface.
