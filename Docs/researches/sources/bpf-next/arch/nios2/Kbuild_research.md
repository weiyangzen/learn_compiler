# Research: sources/bpf-next/arch/nios2/Kbuild

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/Kbuild`
- Purpose/integration: top-level Nios II subdir build list.
- Key symbols/deps: always builds `kernel/`, `mm/`, and `platform/`; keeps `boot/` only in `subdir-` for cleaning support.
- Study notes: boot artifacts are special-case outputs, not part of the normal `obj-y` recursion.
