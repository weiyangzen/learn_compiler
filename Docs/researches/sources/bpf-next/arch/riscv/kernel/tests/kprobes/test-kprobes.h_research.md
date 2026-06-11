# Research: sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes.h

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/kprobes/test-kprobes.h`
Shared constants and extern declarations for the kprobes KUnit test. Defines the expected magic value and split upper/lower parts used by the assembly helpers.

Integration role is the contract between test assembly and C. Risk is low; any change in magic constants must be coordinated across both.
