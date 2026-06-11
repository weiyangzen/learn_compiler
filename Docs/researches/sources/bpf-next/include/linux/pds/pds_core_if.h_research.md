# Research: sources/bpf-next/include/linux/pds/pds_core_if.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pds/pds_core_if.h`
- Describes the lower-level MMIO device-command ABI used to bootstrap and manage a PDS device through BAR0 registers.
- Key content includes PCI IDs/BAR layout constants, `enum pds_core_cmd_opcode`, `enum pds_core_status_code`, driver/device identity structs, core init/reset/FW control commands, VF attribute/control commands, and the BAR register block layouts `struct pds_core_dev_cmd_regs` and `struct pds_core_dev_regs`.
- Dependencies are mostly kernel fixed-width/endian types and page-table/MMIO conventions external to this file. The static size assertions (`64`-byte command, `16`-byte completion, `2048`-byte pages) show the structures are hardware-defined.
- Integration role: this is the pre-AdminQ control plane. The driver writes `cmd`, rings `doorbell`, polls `done`, and exchanges large side-data via `data[]`. Core init wires up AdminQ and NotifyQ, after which higher-level control shifts to `pds_adminq.h`.
- Risks and study notes: command/data access must be serialized exactly as comments describe. There is duplicated device-type sizing state (`PDS_DEV_TYPE_MAX` here and in `pds_common.h`) that must stay in sync. The comments around init in/out overlays are important because command bytes and `data[]` are split across multiple structs.
