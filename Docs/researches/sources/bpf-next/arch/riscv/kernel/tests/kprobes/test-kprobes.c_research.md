# Research: sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes.c`
KUnit driver for the RISC-V kprobes test. It counts entries in `test_kprobes_addresses`, allocates a matching `struct kprobe` array, registers a dummy pre-handler on each address, then executes every function in `test_kprobes_functions` and expects `KPROBE_TEST_MAGIC`.

Key symbols are `kprobe_dummy_handler()`, `test_kprobe_riscv()`, and the `kprobes_riscv` suite definition. Integration role is runtime validation that probe insertion does not change control-flow semantics for the covered instructions. Risk is limited coverage: only the visible instruction forms are tested.
