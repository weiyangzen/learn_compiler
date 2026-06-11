# Research: sources/bpf-next/drivers/scsi/hpsa_cmd.h

Source group: `group-003207-09104e54825d`
Grouped report: `Docs/researches/groups/group-003207-09104e54825d_research.md`

## `sources/bpf-next/drivers/scsi/hpsa_cmd.h`
Purpose: firmware/wire-format header for `hpsa`. It defines command/result codes, transport capability bits, CISS/BMIC request and response layouts, RAID map schema, controller configuration tables, and the exact memory layout/alignment of host-submitted command structures.

Important symbols/configuration:
- Command/status enums and macros: `CMD_*`, TMF statuses, task attributes, transfer directions, message types, reset types.
- Device discovery/report structures: `ReportLUNdata`, `ReportExtendedLUNdata`, `ext_report_lun_entry`, VPD page IDs/status values.
- RAID offload schema: `struct raid_map_data` and `struct raid_map_disk_data`, including endian-qualified fields and `RAID_MAP_MAX_ENTRIES`.
- Core CISS command layout: `union LUNAddr`, `struct CommandListHeader`, `RequestBlock`, `ErrDescriptor`, `SGDescriptor`, `ErrorInfo`, `struct CommandList`.
- I/O accelerator layouts: `struct io_accel1_cmd`, `struct io_accel2_cmd`, `struct io_accel2_scsi_response`, `struct hpsa_tmf_struct`.
- Controller config ABI: `struct CfgTable`, `struct TransTable_struct`, block fetch and reply queue definitions.
- ABI guards: `COMMANDLIST_ALIGNMENT`, `static_assert(offsetof(struct CommandList, refcount) % __alignof__(atomic_t) == 0)`.

Dependencies:
- Includes `<linux/compiler.h>`, `<linux/build_bug.h>`, `<linux/stddef.h>`.
- Forward-declares `struct ctlr_info` and references `struct hpsa_scsi_dev_t`, so it is tightly coupled with `hpsa.h`.
- Uses kernel endianness/layout annotations (`__le*`, `__packed`, `__aligned`).

Integration role:
- This file supplies the exact host-memory objects DMA’d to/from controller firmware. `hpsa.h` runtime code uses these definitions for command pool allocation, SG management, reply parsing, TMF support, and RAID-offload bookkeeping.
- `CfgTable`/`TransTable_struct` appear to be the firmware-discovered capability/config interface that decides active transport mode.

Risks:
- Structure packing/alignment is critical; any change can break firmware interoperability.
- Mixed host-only bookkeeping inside `struct CommandList` after DMA-facing fields requires careful initialization; the comment about `refcount` being last reflects this.
- Several macros encode protocol semantics into bitfields (`TYPE_ATTR_DIR`, `IOACCEL2_*` masks); mistakes here are easy to make and hard to diagnose.
- Large fixed-size arrays (`HPSA_MAX_LUN`, `HPSA_MAX_PHYS_LUN`, many 256-entry maps) imply substantial memory footprint and strict bounds assumptions.

Study notes:
- Treat this as ABI, not ordinary C structs.
- The driver supports three command families in parallel: standard CISS `CommandList`, ioaccel mode 1, and ioaccel mode 2. Understanding when each is chosen is key to following the implementation.
