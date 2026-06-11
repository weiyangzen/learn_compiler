# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_fw.h

Source group: `group-003259-a3ba0a3fd46c`
Grouped report: `Docs/researches/groups/group-003259-a3ba0a3fd46c_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_fw.h`
- Purpose: central firmware/hardware ABI header for qla2xxx, defining mailbox values, NVRAM/init blocks, queue IOCBs, register layouts, flash tables, and status codes.
- Important symbols in the visible subset:
  - Includes `qla_dsd.h`, so DSD layouts become part of ring entry definitions.
  - Port/login metadata: `struct port_database_24xx`, `get_name_list[_extended]`, `vp_database_24xx`.
  - Adapter init/NVRAM: `struct nvram_24xx`, `init_cb_24xx`, `nvram_81xx`, `init_cb_81xx`, with `firmware_options_*` bit definitions including FC-SP security enable bits.
  - Command/status IOCBs: `cmd_type_6`, `cmd_type_7`, `cmd_bidir`, `cmd_type_crc_2`, `sts_entry_24xx`.
  - EDIF-relevant fields: `cmd_type_6.control_flags` contains `CF_EN_EDIF` / `CF_NEW_SA`; `sts_entry_24xx` union exposes `edif_sa_index`.
  - Pass-through/security transport: `purex_entry_24xx`, `els_entry_24xx`, `els_sts_entry_24xx`, `logio_entry_24xx`, `sa-related constants used by EDIF paths`.
  - Hardware register block: `struct device_reg_24xx` and extensive register/flash/semaphore constants.
- Dependencies/configuration:
  - Pulls in Linux NVMe and NVMe-FC headers.
  - Many definitions are packed/little-endian and clearly firmware-facing.
- Integration role:
  - Serves as the binary contract for IOCBs and register programming used throughout the driver; `qla_edif.c` directly builds and interprets several of these entries.
  - `qla28xx_start_scsi_edif` specifically depends on `cmd_type_6` layout and the EDIF control bits defined here.
- Risks:
  - This file is ABI-sensitive: structure packing, field order, and endian annotations must match firmware exactly.
  - Some unions reinterpret the same bytes for multiple protocols/features; incorrect status-path decoding would be easy.
- Study notes:
  - For the EDIF subset, focus on `cmd_type_6`, `sts_entry_24xx`, `purex_entry_24xx`, `els_entry_24xx`, and `logio_entry_24xx`.
  - The rest of the file is broader hardware contract surface for initialization, flash, and queue control.
