# Research: sources/bpf-next/tools/testing/cxl/test/mock.h

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/test/mock.h`
- Purpose: interface contract for CXL mock operations and related helpers.
- Important symbols: `struct cxl_mock_ops` callback table for ACPI parsing, decoder setup, CDAT parsing, DAX/hmem hooks, resource intersection hooks; registration helpers; `hmem_test_init/exit`.
- Dependencies: Linux list/ACPI/DAX/CXL types.
- Integration role: shared ABI between `cxl.c`, `mock.c`, and helpers like `mock_acpi.c`.
- Risks: callback table is large and semantically dense; adding/removing fields is a cross-file API change.
- Study notes: the callback set mirrors exactly the kernel touchpoints the harness needs to override.
