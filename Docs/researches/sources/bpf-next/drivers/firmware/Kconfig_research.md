# Research: sources/bpf-next/drivers/firmware/Kconfig

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/Kconfig`
- Purpose: top-level Kconfig menu for firmware-related drivers and protocol stacks.
- Important symbols/config: defines many selectable firmware features including `ARM_SCPI_PROTOCOL`, `ARM_SDE_INTERFACE`, `EDD`, `FIRMWARE_MEMMAP`, `DMIID`, `ISCSI_IBFT`, `RASPBERRYPI_FIRMWARE`, `FW_CFG_SYSFS`, `SYSFB_SIMPLEFB`, `TI_SCI_PROTOCOL`, `TURRIS_MOX_RWTM`; pulls in submenus via `source`.
- Dependencies/integration: acts as the feature gate for corresponding objects in `drivers/firmware/Makefile` and nested subdirectories like `arm_ffa/`, `arm_scmi/`, `efi/`, `psci/`.
- Risks: configuration coupling is significant; several options alter boot/runtime behavior, sysfs ABI, or secure-monitor usage. Some defaults are architecture-specific or conditional, so build/runtime matrix matters.
- Study notes: this file is the control-plane entry point for the later `arm_ffa` and `arm_scmi` code; track symbol names here first when analyzing reachability.
