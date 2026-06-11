# Research: sources/bpf-next/arch/powerpc/lib/copypage_64.S

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/copypage_64.S`
Generic `copy_page` implementation with feature-fixup-based selection and optional cache-block pre-zero/touch setup. It can branch to `copypage_power7` depending on CPU feature fixups, and has a second feature section to use cache-block zeroing/touch instructions when available. Study notes: this is page-copy hot code, so the PC-relative toolchain workaround and feature-fixup placement are as important as the copy loop itself.
