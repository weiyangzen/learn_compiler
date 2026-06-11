# Research: sources/bpf-next/drivers/scsi/vmw_pvscsi.h

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/vmw_pvscsi.h`
Purpose: hardware/ABI header for VMware PVSCSI, defining registers, commands, ring descriptors, config pages, interrupts, and driver-visible constants.

Important symbols/configuration:
- Register offsets: `enum PVSCSIRegOffset`.
- Command opcodes and descriptors: `enum PVSCSICommands`, `PVSCSICmdDesc*`.
- Ring/message/config structures: `PVSCSIRingsState`, `PVSCSIRingReqDesc`, `PVSCSIRingCmpDesc`, `PVSCSIRingMsgDesc`, `PVSCSIConfigPageController`.
- SG ABI: `PVSCSISGElement` and `PVSCSI_FLAG_CMD_*`.
- Interrupt masks and MMIO layout sizing: `PVSCSI_INTR_*`, `PVSCSI_MEM_SPACE_*`.
- Driver constants: `PVSCSI_DRIVER_VERSION_STRING`, queue/ring maxima, `PCI_DEVICE_ID_VMWARE_PVSCSI`.

Dependencies:
- Linux integer types and `PAGE_SIZE`.
- Consumed directly by `vmw_pvscsi.c`.

Integration role:
- Defines the exact shared-memory and MMIO contract between guest driver and VMware virtual device.
- Size/alignment-sensitive `__packed` structs make this effectively the device ABI.

Risks:
- `MASK(n)` uses `(1 << (n))`; callers must avoid overflow-sized `n`.
- Descriptor comments note constraints not enforced by type system, such as nonzero context values and power-of-two page counts.
- Any struct layout drift would break hypervisor communication.

Study notes:
- Read comments closely; they contain behavioral rules beyond field definitions.
- This file is the authoritative spec for the ring protocol as implemented by the Linux driver.
