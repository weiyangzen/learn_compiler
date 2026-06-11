# Research: sources/bpf-next/include/linux/psci.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/psci.h`
Purpose: ARM PSCI firmware interface declarations. Key items are power-state type macros, ToS/OSI helpers, `struct psci_operations psci_ops`, PSCI 0.1 function ID struct, and DT/ACPI init entry points gated by `CONFIG_ARM_PSCI_FW` and `CONFIG_ACPI`. Integration is with firmware calls via `<linux/arm-smccc.h>`; risk is that availability is configuration- and platform-dependent, so callers must not assume ACPI or DT init hooks exist.
