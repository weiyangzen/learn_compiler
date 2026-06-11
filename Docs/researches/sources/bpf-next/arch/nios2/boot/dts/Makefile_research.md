# Research: sources/bpf-next/arch/nios2/boot/dts/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/boot/dts/Makefile`
- Purpose/integration: builds built-in DTBs for Nios II.
- Key symbols/deps: `dtb-y` from `CONFIG_BUILTIN_DTB_NAME` and wildcard expansion under `CONFIG_OF_ALL_DTBS`.
- Study notes: simple build glue; board DT selection is external to this file.
