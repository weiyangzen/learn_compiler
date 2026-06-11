# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/Makefile

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/Makefile`
Builds the runtime module-linking test module `test_module_linking.o`. It groups relocation tests into `test_sub*`, `test_set*`, optional `test_uleb128.o` behind `CONFIG_AS_HAS_ULEB128`, and the KUnit entry file.

Integration role is toolchain/linker-relocation coverage for loadable modules. Study note: the object list is deliberately relocation-centric, not feature-centric.
