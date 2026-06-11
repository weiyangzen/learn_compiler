# Research: sources/bpf-next/arch/riscv/kernel/tests/kprobes/Makefile

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/Makefile`
Build rules for the kprobes KUnit module. It creates `kprobes_riscv_kunit.o` from `test-kprobes.o` and `test-kprobes-asm.o`.

Integration role is straightforward module composition. The split C/assembly layout mirrors the test strategy: assembly generates probe targets, C drives registration and assertions.
