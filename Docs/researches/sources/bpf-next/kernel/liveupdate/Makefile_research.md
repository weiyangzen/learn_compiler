# Research: sources/bpf-next/kernel/liveupdate/Makefile

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/Makefile`
- Purpose/integration: build wiring for KHO and LUO objects.
- Key symbols/deps: `luo-y` aggregates `luo_core.o`, `luo_file.o`, `luo_flb.o`, `luo_session.o`; feature objects are tied to config symbols `CONFIG_KEXEC_HANDOVER*` and `CONFIG_LIVEUPDATE`.
- Risks/study notes: `luo.o` is a multi-object composite; tracing runtime behavior requires following all four LUO source files together.
