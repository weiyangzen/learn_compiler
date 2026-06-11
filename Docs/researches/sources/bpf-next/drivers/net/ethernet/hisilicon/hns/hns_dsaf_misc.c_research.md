# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.c

Source group: `group-002462-3934f08f2e6c`
Grouped report: `Docs/researches/groups/group-002462-3934f08f2e6c_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.c`
- Purpose: board/platform helper layer for resets, LEDs, PHY-interface detection, SFP presence, and serdes loopback, with separate OF and ACPI implementations.
- Important symbols/config: `hns_misc_op_get()` builds the `struct dsaf_misc_op` vtable; ACPI DSM operations are keyed by `hns_dsaf_acpi_dsm_guid`; reset helpers (`hns_dsaf_rst*`, `hns_dsaf_ge_srst*`, `hns_ppe_srst*`) abstract subcontroller bit layouts.
- Dependencies/integration: consumed by DSAF core and MAC code through `dsaf_dev->misc_op`; uses regmap/syscon for OF and DSM calls for ACPI.
- Risks/study notes: behavior varies substantially by firmware interface, chip version, and debug mode. Missing DSM objects often degrade to warnings rather than hard failure. Serdes loopback programming is very hardware-specific, including lane mapping and v2 access-selection behavior.
