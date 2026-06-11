# Research: sources/binutils-gdb/gold/testsuite/aarch64_relocs.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/aarch64_relocs.sh`
Validates the disassembly/relocation dump from `aarch64_relocs.s` by checking both decoded immediates and relocation annotations around each label. Integration is entirely text-based against `aarch64_relocs.stdout`; risk is verbosity and fragility, but it gives very precise failure localization per relocation flavor.
