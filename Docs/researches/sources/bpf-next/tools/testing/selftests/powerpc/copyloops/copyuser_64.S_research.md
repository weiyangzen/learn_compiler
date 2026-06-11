# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copyuser_64.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/copyuser_64.S`
Purpose: userspace build of the kernel’s generic 64-bit `__copy_tofrom_user` path, including fast aligned copies, unaligned cases, page-sized special handling, and elaborate fault fixups. Important symbols/macros are `SELFTEST_CASE`, `lex`/`stex`, `.Lld_exc` / `.Lst_exc`, `.Lcopy_page_4K`, and the copied feature-section logic that toggles behavior for CPU cases like POWER6. Integration is core to the copyloop validation suite; risks are high because exception-table offsets, saved original arguments, and r3-offset arithmetic all must stay perfectly in sync.
