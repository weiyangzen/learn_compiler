# Research: sources/bpf-next/drivers/scsi/pmcraid.h

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/pmcraid.h`
- Purpose: firmware/driver contract header defining MMIO bit meanings, command opcodes, IOASC codes, packed DMA structures, per-adapter/per-command state, ioctl headers, and logging helpers.
- Important symbols/config: `pmcraid_ioarcb`, `pmcraid_ioasa`, `pmcraid_control_block`, `pmcraid_config_table{,_entry,_entry_ext}`, `pmcraid_cmd`, `pmcraid_instance`, `pmcraid_resource_entry`, reset-state bits, HCAM/LDN/CCN structs, and `pmcraid_ioasc_error_table`.
- Dependencies: kernel type/endian annotations, SCSI core types, netlink/genetlink types, cdev support. Layout/alignment attributes are ABI-critical because these structs are DMAed to firmware.
- Integration role: centralizes all binary-tooling-relevant definitions used by `pmcraid.c`; also defines user-facing ioctl signature and event message headers shared with user space.
- Risks: packed/aligned structs plus mixed `__le`/`__be` fields make endian/layout mistakes high-impact; the header also contains duplicated/typo-prone error-table entries and many magic constants whose correctness depends on firmware documentation not shown here.
- Study notes: treat this file as the hardware map first, then read `pmcraid.c` against it; understanding `request_flags*`, HRRQ toggle semantics, and resource-address macros unlocks most of the implementation.
