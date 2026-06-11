# Research: sources/bpf-next/include/xen/acpi.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/acpi.h`
Xen/ACPI glue for Dom0 sleep and GSI handling: it declares hypervisor sleep notification hooks, installs Xen-aware ACPI suspend behavior in `xen_acpi_sleep_register`, and exposes GSI lookup/setup helpers. Integration is gated by `CONFIG_XEN_DOM0`; risks are compile-time dual behavior, direct mutation of global ACPI hooks, and a likely typo in `pm1b_cnd` naming that warrants checking callsites.
