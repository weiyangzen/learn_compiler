# Research: sources/bpf-next/drivers/scsi/bfa/bfa_defs.h

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_defs.h`
- Purpose: large public definition header for adapter manufacturing data, status codes, IOC/adapter attributes, AEN payloads, PCI/chip identification, boot configuration, ASIC block config, SFP EEPROM layout, flash partition metadata, diagnostic payloads, and PHY query/stat schemas.
- Important symbols/config: `enum bfa_status` is the central public status code space; `bfa_mfg_is_mezz()` / `bfa_asic_id_*()` classify hardware families; `struct bfa_adapter_attr_s`, `struct bfa_ioc_attr_s`, `struct bfa_mfg_block_s`, `struct bfa_flash_attr_s`, and the SFP structs are ABI-like payload carriers shared across layers.
- Dependencies: includes `bfa_fc.h` for FC wire/storage types and `bfad_drv.h` for kernel-facing base types.
- Integration role: this file defines much of the user/API-visible and firmware-data-visible schema used by IOC, port, diag, flash, PHY, and manufacturing/VPD code paths.
- Risks: many structs are `#pragma pack(1)` and contain bitfields or big-endian fields, so layout changes are high-risk; enum numeric values look externally significant; hardware-classification macros gate core behavior in `bfa_core.c`.
- Study notes: separate this file mentally into domains: manufacturing/PCI identity, IOC/adapter attrs, boot/flash config, transceiver/SFP layout, and diagnostics.
