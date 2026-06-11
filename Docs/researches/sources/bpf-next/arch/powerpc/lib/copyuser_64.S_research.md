# Research: sources/bpf-next/arch/powerpc/lib/copyuser_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/copyuser_64.S`
Primary 64-bit usercopy implementation plus a feature-fixup redirect to the POWER7 variant when appropriate. It contains aligned, source-unaligned, destination-unaligned, and 4K whole-page paths, with custom exception handlers that compute uncopied bytes and in read-fault cases may continue bytewise to maximize copied data. The subtle part is the `r3_offset`-based exception-table trick: handler addresses depend on instruction position, so local edits here are high risk.
