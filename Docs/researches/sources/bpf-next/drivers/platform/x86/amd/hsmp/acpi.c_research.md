# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/acpi.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/acpi.c`
- Purpose: ACPI-based HSMP frontend that discovers mailbox MMIO/register offsets from `_CRS` and `_DSD`, validates the interface, and exposes sysfs/bin attributes per socket.
- Key symbols/config: `acpi_hsmp_uuid` identifies the expected `_DSD` schema; `hsmp_read_acpi_dsd()` extracts `MsgIdOffset`, `MsgArgOffset`, `MsgRspOffset`; attribute helpers decode packed mailbox responses into bandwidth, firmware version, frequency limits, etc.
- Dependencies/integration: fills `hsmp_pdev->sock[]` from shared `get_hsmp_pdev()`, uses `hsmp_test()`, `hsmp_cache_proto_ver()`, optional `hsmp_get_tbl_dram_base()`, `hsmp_create_sensor()`, and registers a single misc device once across sockets.
- Risks/study notes: parsing assumes a very specific `_DSD` package shape and exact property names; global `hsmp_pdev` means multi-instance behavior is centralized, not per-platform-device; sysfs visibility of the metric table depends on protocol version 6.
