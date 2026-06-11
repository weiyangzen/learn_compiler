# Research: sources/bpf-next/include/linux/arm_mpam.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/arm_mpam.h`
- Purpose: Arm MPAM / resctrl integration header for ACPI table parsing, MSC/RIS creation, requestor registration, and architecture-specific resctrl hooks.
- Important symbols: `enum mpam_msc_iface`, `enum mpam_class_types`, `MPAM_CLASS_ID_DEFAULT`, ACPI helpers `acpi_mpam_parse_resources()` / `acpi_mpam_count_msc()`, `mpam_ris_create()`, many `resctrl_arch_*` hooks, and `mpam_register_requestor()`.
- Dependencies/integration: depends on ACPI MPAM table types, `resctrl_types.h`, and `CONFIG_ACPI_MPAM` / `CONFIG_ARM64_MPAM_DRIVER`.
- Risks/study notes: much of the header is capability plumbing rather than implementation. Registration timing matters: `mpam_register_requestor()` can fail if user-visible limits were already published.
