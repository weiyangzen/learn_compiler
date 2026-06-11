# Research: sources/bpf-next/tools/include/linux/zalloc.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/zalloc.h`
Purpose: small allocation API for zero-initialized heap blocks and pointer-clearing free.

Important symbols/configuration: `zalloc(size_t)`, `__zfree(void **)`, `zfree(ptr)` macro casting to double-pointer.

Dependencies/integration: standalone declaration header used by tools sources.

Risks/study notes: `zfree` expects an lvalue pointer variable, not an arbitrary expression.
