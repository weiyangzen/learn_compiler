# Research: sources/bpf-next/arch/loongarch/Kbuild

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/loongarch/Kbuild`
Purpose: top-level LoongArch subdirectory build map. Key items: builds `kernel/`, `mm/`, `net/`, `vdso/`, optional `kvm/`, and marks `boot/` as a clean-only subdir. Integration: architecture build entry. Risks/study: no logic here beyond directory composition.
