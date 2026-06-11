# Research: sources/bpf-next/arch/riscv/kernel/tests/Kconfig.debug

Source group: `group-000859-f6eed79f3421`
Grouped report: `Docs/researches/groups/group-000859-f6eed79f3421_research.md`

## `sources/bpf-next/arch/riscv/kernel/tests/Kconfig.debug`
Kconfig menu for RISC-V kernel runtime tests. It defines assembler capability probe `AS_HAS_ULEB128`, a parent menu `RUNTIME_KERNEL_TESTING_MENU`, and two KUnit test configs: `RISCV_MODULE_LINKING_KUNIT` and `RISCV_KPROBES_KUNIT`.

Dependencies are explicit: KUnit, and for kprobes tests additionally `KPROBES`. Integration role is build-time enablement of arch self-tests. Study note: the help text shows these are intended for kernel developers and boot-time TAP output, not production builds.
