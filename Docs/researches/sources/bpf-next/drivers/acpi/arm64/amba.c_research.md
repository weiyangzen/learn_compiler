# Research: sources/bpf-next/drivers/acpi/arm64/amba.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/amba.c`
- Purpose: ACPI scan handler that instantiates AMBA devices for selected ACPI IDs on ARM64.
- Important symbols/configuration: supported HID list `ARMH0061` and `ARMH0330`, `amba_register_dummy_clk()`, `amba_handler_attach()`, scan handler `amba_handler`.
- Dependencies: ACPI enumeration/resource APIs, AMBA bus APIs, clock framework.
- Integration role: during ACPI scan it converts matched ACPI nodes into `amba_device` instances, harvesting the first MEM resource and up to `AMBA_NR_IRQS` interrupts, and optionally parenting them under an already materialized parent physical device.
- Risks: only the first memory resource is used; extra MEM resources are ignored. Dummy clock registration is global and unconditional once `acpi_amba_init()` runs.
- Study notes: device creation is skipped when the ACPI node already has a physical node attached, avoiding duplicate enumeration.
