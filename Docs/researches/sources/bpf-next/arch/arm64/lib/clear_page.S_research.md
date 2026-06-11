# Research: sources/bpf-next/arch/arm64/lib/clear_page.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/clear_page.S`
Page-sized zeroing primitive exported as `clear_page`, with fast MOPS path when `CONFIG_AS_HAS_MOPS` and CPU capability allow it, else DC ZVA-based clearing, else scalar 64-byte stores. Dependencies are page-size constants, alternative patching, and `dczid_el0`; it is used by higher-level page allocation/initialization paths. Risks are feature-dependent execution and assumptions about page alignment/size; useful to compare with `memset.S` and MTE zero/tag helpers.
