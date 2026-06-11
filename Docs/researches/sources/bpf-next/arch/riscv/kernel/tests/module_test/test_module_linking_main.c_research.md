# Research: sources/bpf-next/arch/riscv/kernel/tests/module_test/test_module_linking_main.c

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/module_test/test_module_linking_main.c`
KUnit entrypoint for relocation/linking tests. It declares external assembly helpers for SET/SUB/ULEB relocation forms and verifies each returns zero after internal self-checks.

Important functions are `run_test_set()`, `run_test_sub()`, and `run_test_uleb()`; all use `CHECK_EQ` over the helper return values. Integration role is light: the interesting relocation semantics live in the assembly sources. Risk is mainly that failures only report numeric mismatch, so diagnosing which relocation encoding failed may require reading the corresponding assembly.
