# Research: sources/bpf-next/drivers/acpi/hed.c

Source group: `group-001032-fa1be9d0d688`
Grouped report: `Docs/researches/groups/group-001032-fa1be9d0d688_research.md`

## `sources/bpf-next/drivers/acpi/hed.c`
- Purpose: driver for the ACPI Hardware Error Device (`PNP0C33`), forwarding SCI-based hardware error notifications to kernel listeners.
- Important symbols/config: singleton `hed_handle`; blocking notifier head `acpi_hed_notify_list`; exported register/unregister APIs.
- Dependencies: ACPI device notify handler install/remove, platform driver core, external `<acpi/hed.h>` consumers.
- Integration role: provides a firmware-originated error-notification path used by HEST/GHES-style consumers that rely on ACPI SCI signaling.
- Risks: only one HED is supported; notifier callback receives no payload beyond “something happened,” so consumers must fetch context elsewhere.
- Study notes: logic is intentionally small: probe installs notify handler, callback fans out via blocking notifier chain.
