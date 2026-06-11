# Research: sources/bpf-next/arch/parisc/kernel/vdso32/gen_vdso_offsets.sh

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso32/gen_vdso_offsets.sh`
- Purpose/integration: Extracts `__kernel_*` symbol offsets from the built 32-bit vDSO ELF and emits preprocessor macros.
- Key symbols/deps/risks/study notes: the script is just a `sed` filter producing `#define vdso32_offset_* 0x...`. It is simple but format-sensitive: any symbol naming drift or `nm` output shape change breaks offset header generation.
