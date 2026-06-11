# Research: sources/bpf-next/drivers/acpi/sbshc.h

Source group: `group-001036-2f8062dbe2c5`
Grouped report: `Docs/researches/groups/group-001036-2f8062dbe2c5_research.md`

## `sources/bpf-next/drivers/acpi/sbshc.h`
- Purpose: public ACPI SMBus HC interface for in-kernel users.
- Important symbols: protocol enum encodes SMBus operations exactly as controller register values; `enum acpi_sbs_device_addr` defines known SBS slave IDs used by alarm filtering; `smbus_alarm_callback` is the callback ABI.
- Dependencies/integration: forward-declares `struct acpi_smb_hc` and exports function prototypes implemented in `sbshc.c`; uses kernel `u8`-typed arguments, so consumers are expected to include normal kernel integer headers transitively.
- Risks/study notes: interface is thin and assumes callers know which protocols are read vs write and how large `data` buffers must be; no struct definition means controller lifetime is owned entirely by the driver.
