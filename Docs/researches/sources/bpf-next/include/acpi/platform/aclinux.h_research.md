# Research: sources/bpf-next/include/acpi/platform/aclinux.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/platform/aclinux.h`
- Purpose: Linux-specific ACPICA environment header for both kernel and userspace builds.
- Important symbols: kernel include guard enforcement against direct `<acpi/acpi.h>` use, Linux config feature mappings (`CONFIG_PCI`, `CONFIG_ACPI_REDUCED_HARDWARE_ONLY`, debugger flags), type overrides (`acpi_spinlock`, `acpi_uintptr_t`), Linux-specific exports, and large sets of alternate OSL prototype declarations.
- Dependencies/integration: central bridge between generic ACPICA and Linux kernel/userspace conventions. It selects machine width, allocation semantics, logging prefixes, and many prototype replacements.
- Risks/study notes: `__KERNEL__` vs userspace paths diverge heavily. In kernel builds it also provides stub-generation macros when `CONFIG_ACPI` is off, which is important for linkability across optional ACPI subsystems.
