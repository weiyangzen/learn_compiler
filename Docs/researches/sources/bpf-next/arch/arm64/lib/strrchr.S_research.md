# Research: sources/bpf-next/arch/arm64/lib/strrchr.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/strrchr.S`
Straightforward byte-scan `strrchr` retaining the last seen match until hitting NUL. It exports a weak symbol and does not attempt word-at-a-time acceleration. Risk is negligible; useful mainly as a baseline/simple assembly example.
