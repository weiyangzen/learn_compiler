# Research: sources/bpf-next/drivers/scsi/3w-xxxx.h

Source group: `group-003167-6bb837a88d77`
Grouped report: `Docs/researches/groups/group-003167-6bb837a88d77_research.md`

## `sources/bpf-next/drivers/scsi/3w-xxxx.h`

- Purpose: header for the 3ware `3w-xxxx` Linux SCSI driver. It defines the firmware ABI surface: register bits, opcodes, AEN/event codes, packed command/IOCTL wire structs, queue sizing constants, and the per-adapter state block `TW_Device_Extension`.
- Important symbols/configuration:
  - `tw_aen_string[]` maps controller AEN codes to human-readable messages; sparse designated initializers imply only selected event IDs are known.
  - `tw_sense_table[][4]` translates controller/ATA error codes into SCSI sense tuples.
  - Register/control/status bit macros such as `TW_CONTROL_*`, `TW_STATUS_*`, queue register address macros, and convenience MMIO operations like `TW_SOFT_RESET(x)`.
  - Wire-format structs are packed with `#pragma pack(1)`: `TW_SG_Entry`, `TW_Command`, `TW_Ioctl`, `TW_New_Ioctl`, `TW_Passthru`, `TW_Response_Queue`.
  - Queue/limits constants drive sizing and protocol assumptions: `TW_Q_LENGTH` 256, `TW_MAX_SLOT` 32, `TW_MAX_SGL_LENGTH` 62, `TW_MAX_CMDS_PER_LUN` 254, `TW_MAX_CDB_LEN` 16.
  - `TW_Device_Extension` holds MMIO base, DMA-aligned command buffers, free/pending queues, command state machine, AEN ring, reset/ioctl synchronization, and attached SCSI host/device references.
- Dependencies:
  - Directly includes only `<linux/types.h>`, but types in `TW_Device_Extension` require surrounding driver compilation context for `struct pci_dev`, `struct scsi_cmnd`, `struct Scsi_Host`, `struct mutex`, `wait_queue_head_t`, `HZ`, and `outl`.
  - Register access macros assume x86-style port/MMIO helpers are available.
- Integration role: this file is the contract between the main driver C file(s), the controller firmware command layout, and Linux SCSI midlayer bookkeeping. Any code issuing commands or interpreting interrupts depends on these offsets and packed layouts matching hardware exactly.
- Risks:
  - `static char *tw_aen_string[]` should be effectively immutable; writable string pointers are legacy style.
  - Heavy use of packed structs, bit-manipulating macros, and fixed-size DMA layouts is ABI-sensitive; accidental field reordering or compiler/packing changes would break hardware I/O.
  - Many limits are controller-specific and easy to misuse across 6000 vs 7000 alignment differences (`TW_ALIGNMENT_6000` vs `TW_ALIGNMENT_7000`).
  - Macros perform side effects (`outl`) without sequencing protection; callers must already handle locking/ordering.
- Study notes:
  - Trace the lifecycle around `TW_Command`, `TW_Passthru`, and `TW_New_Ioctl`; they are the central firmware payloads.
  - `TW_S_*` state bits and queue arrays in `TW_Device_Extension` are the key to understanding request flow.
  - The header mixes controller generations and compatibility concerns in one place; watch for constants keyed to “6000”, “7000”, or old/new firmware comments.
