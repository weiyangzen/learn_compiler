# Research: sources/bpf-next/tools/testing/nvdimm/acpi_nfit_test.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/acpi_nfit_test.c`
- Purpose: watermark/mock companion for ACPI NFIT testing plus an override for dirty-shutdown status.
- Important symbols: `nfit_test_watermark(acpi_nfit)` emits `acpi_nfit_test()`, and strong definition `nfit_intel_shutdown_status()` sets `NFIT_MEM_DIRTY_COUNT` and `dirty_shutdown = 42`.
- Dependencies: `watermark.h`, `<nfit.h>`, kernel module infrastructure.
- Integration role: ensures test modules bind against mocked test implementations rather than stock base-tree behavior, and injects deterministic shutdown metadata.
- Risks: strong override behavior is link-order sensitive by design.
- Study notes: the `42` value is echoed elsewhere in tests/sysfs expectations, so it is part of the visible contract.
