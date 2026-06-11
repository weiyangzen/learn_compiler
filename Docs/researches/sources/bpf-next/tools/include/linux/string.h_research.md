# Research: sources/bpf-next/tools/include/linux/string.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/string.h`
Purpose: tools-side string utility declarations plus a few inline helpers.

Important symbols/configuration: declarations for `memdup`, `argv_split`, `strtobool`, `str_error_r`, `strreplace`, `skip_spaces`, `strim`, `remove_spaces`, `memchr_inv`, `memparse`; `strscpy` is aliased to `strcpy`; inline `strstarts` and `str_ends_with`.

Dependencies/integration: wraps libc `<string.h>` while exposing kernel-style utility names.

Risks/study notes: `#define strscpy strcpy` drops kernel `strscpy` truncation semantics and error signaling; that is the main semantic trap here.
