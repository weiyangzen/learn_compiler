# Research: sources/bpf-next/drivers/acpi/arm64/apmt.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/apmt.c`
- Purpose: parses the ARM APMT table and creates platform devices for CoreSight architectural PMU blocks.
- Important symbols/configuration: `DEV_NAME` `"arm-cs-arch-pmu"`, `apmt_table`, `apmt_init_resources()`, `apmt_add_platform_device()`, `apmt_init_platform_devices()`, `acpi_apmt_init()`.
- Dependencies: ACPI APMT structures, GSI registration, platform-device resource/data APIs, static ACPI fwnode allocation.
- Integration role: preserves the APMT table mapping for runtime node-pointer use, converts each APMT node into a platform device with page resources plus optional overflow IRQ, and attaches a unique static fwnode.
- Risks: table lifetime is intentionally extended by not calling `acpi_put_table()` on success; node pointers stored in platform data therefore depend on that contract. Partial failures abort enumeration.
- Study notes: the per-device platform data is a copied pointer to the original table node, not a deep copy of node contents.
