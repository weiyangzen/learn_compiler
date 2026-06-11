# Research: sources/bpf-next/arch/parisc/kernel/vdso64/gen_vdso_offsets.sh

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/gen_vdso_offsets.sh`
- Purpose/integration: 64-bit vDSO symbol-offset extractor.
- Key symbols/deps/risks/study notes: identical structure to the 32-bit version, emitting `vdso64_offset_*` macros from `nm` output. Same format fragility applies.
