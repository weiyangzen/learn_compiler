# Research: sources/bpf-next/include/vdso/page.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/page.h`
Purpose: page-size/mask constants for vDSO code derived from `CONFIG_PAGE_SHIFT`. Risk is explicit 32-bit vs 64-bit `PAGE_MASK` behavior, called out in comments.
