# Research: sources/bpf-next/drivers/platform/wmi/tests/Kconfig

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/tests/Kconfig`
- Purpose: KUnit configuration for WMI helper tests.
- Important config: `ACPI_WMI_MARSHALLING_KUNIT_TEST` and `ACPI_WMI_STRING_KUNIT_TEST`, both defaulting on under `KUNIT_ALL_TESTS`.
- Integration role: keeps helper-level tests close to the core WMI implementation.
- Risks: none in runtime behavior; only affects test build coverage.
- Study notes: these tests cover helper semantics, not end-to-end ACPI/WMI firmware interaction.
