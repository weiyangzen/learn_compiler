# Research: sources/bpf-next/arch/arm64/mm/Makefile

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/Makefile`
Build manifest for arm64 MM sources. It always includes core paging/fault/cache/flush/context pieces and conditionally adds contiguous-PTE, hugetlb, ptdump, MTE swap, GCS, and KASAN init units based on config. Study role is identifying feature entry points and sanitizer exceptions such as `KASAN_SANITIZE_* := n`.
