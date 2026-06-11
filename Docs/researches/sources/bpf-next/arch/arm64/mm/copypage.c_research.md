# Research: sources/bpf-next/arch/arm64/mm/copypage.c

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/mm/copypage.c`
High-page copy logic wrapping `copy_page()` with KASAN and MTE tag propagation. It handles normal pages and hugetlb folios differently, copying tags only when source tagging state requires it and resetting KASAN tags on destination. Integration is memory migration/COW/user-page copy paths; study note: the key value is the policy around when MTE tags are preserved versus initialized.
