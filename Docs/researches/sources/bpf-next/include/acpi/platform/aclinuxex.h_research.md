# Research: sources/bpf-next/include/acpi/platform/aclinuxex.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/platform/aclinuxex.h`
- Purpose: Linux “extra” ACPICA environment header with kernel-only implementation details and macro/function overrides.
- Important symbols: software 64/32 divide helpers when native divide is absent, declarations for `acpi_os_initialize()/terminate()`, allocation macros choosing `GFP_ATOMIC` when interrupts are disabled, lock creation/deletion helpers, and trivial debugger/readability stubs.
- Dependencies/integration: extends `aclinux.h` and relies on kernel memory allocation, spinlock, and current-task facilities.
- Risks/study notes: allocation macros being macros rather than functions is intentional for accounting tags. The `irqs_disabled()` path is a subtle resume/boot correctness detail worth remembering.
