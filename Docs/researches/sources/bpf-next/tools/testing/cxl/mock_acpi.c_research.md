# Research: sources/bpf-next/tools/testing/cxl/mock_acpi.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/testing/cxl/mock_acpi.c`
- Purpose: helper for finding a CXL host bridge ACPI device, with special handling for mocked bridges.
- Important symbols: `to_cxl_host_bridge()`, `get_cxl_mock_ops()`, `acpi_pci_find_root()`, `ACPI0016` HID check.
- Dependencies: ACPI core, `cxl_mock_ops` interface from `test/mock.h`, platform-device detection.
- Integration role: participates in steering ACPI/CXL discovery toward mock objects when test topology is active.
- Risks: relies on device-type assumptions (`dev_is_platform`, ACPI HID string, root finding); wrong classification could make tests bind to real infrastructure accidentally.
- Study notes: mock path is deliberately short-circuited before normal ACPI logic.
