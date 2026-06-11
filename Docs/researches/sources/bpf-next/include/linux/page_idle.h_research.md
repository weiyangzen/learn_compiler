# Research: sources/bpf-next/include/linux/page_idle.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/page_idle.h`
- Compatibility layer for page-idle/young tracking when 64-bit page flags do not have room.
- Important symbols/config: under `CONFIG_PAGE_IDLE_FLAG && !CONFIG_64BIT`, it reimplements `folio_test/set/test_clear_young()` and `folio_test/set/clear_idle()` via `page_ext` bits.
- Dependencies/integration: bridges `page-flags.h` API names to `page_ext` storage so upper layers can use a uniform interface.
- Risks/study notes: every operation acquires/releases a `page_ext`, so the fallback path is more expensive and can return false/no-op if page extensions are unavailable.
