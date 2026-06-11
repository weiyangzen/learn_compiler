# Research: sources/bpf-next/include/acpi/apei.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/acpi/apei.h`
- Purpose: public kernel-facing APEI/ERST interface for ACPI Platform Error Interface support, especially error record persistence and HEST/GHES initialization hooks.
- Important symbols: ERST ioctl numbers (`APEI_ERST_CLEAR_RECORD`, `APEI_ERST_GET_RECORD_COUNT`), `enum hest_status`, init hooks (`acpi_ghes_init`, `acpi_hest_init`), ERST record APIs (`erst_write`, `erst_read`, `erst_clear`), and arch callbacks for machine-check/memory-error reporting.
- Dependencies/integration: includes `<linux/acpi.h>`, `<linux/cper.h>`, and ioctl definitions; functionality is heavily gated by `CONFIG_ACPI_APEI` and `CONFIG_ACPI_APEI_GHES`, with inline stubs when disabled.
- Risks/study notes: callers must handle config-disabled stubs and `ssize_t`/iterator-style ERST APIs correctly. This header is the handoff between generic ACPI plumbing and architecture-specific RAS reporting.
