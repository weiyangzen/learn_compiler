# Research: sources/bpf-next/arch/arm/probes/kprobes/Makefile

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/Makefile`
- Purpose: build selection for ARM kprobes implementation, tests, and optprobes.
- Important configuration: `obj-$(CONFIG_KPROBES)` always pulls in `core.o`, `actions-common.o`, `checkers-common.o`; `CONFIG_THUMB2_KERNEL` selects Thumb action/checker objects, otherwise ARM action/checker plus `opt-arm.o` under `CONFIG_OPTPROBES`; `CONFIG_ARM_KPROBES_TEST` builds `test-kprobes.o`.
- Dependencies: tightly coupled to Kconfig symbols and ISA mode.
- Integration role: chooses the active backend and test inventory; also disables KASAN for action objects, likely because inline-asm emulation stubs are sensitive to instrumentation.
- Risks: Thumb builds do not compile `opt-arm.o`; test composition changes materially across ISA mode.
