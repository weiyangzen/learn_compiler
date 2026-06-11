# Research: sources/bpf-next/drivers/scsi/bfa/bfi.h

Source group: `group-003188-5bf10cce78ed`
Grouped report: `Docs/researches/groups/group-003188-5bf10cce78ed_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfi.h`
Purpose: defines the low-level firmware interface (BFI) message formats, DMA segment conventions, queue structures, and hardware-facing enums shared by the driver and adapter firmware.

Important symbols/configuration: core transport types include `struct bfi_mhdr_s`, `union bfi_addr_u`, `struct bfi_sge_s`, `struct bfi_sgpg_s`, and queue helpers/macros like `BFI_MSGQ_FREE_CNT`. Message-class enums (`enum bfi_mclass`) partition firmware services. This file also declares many H2I/I2H message layouts for IOC, port, ABLK, CEE, SFP, flash, diagnostics, PHY, FRU, and related services. Packing is explicit via `#pragma pack(1)` in large regions.

Dependencies: imports shared definitions from `bfa_defs.h` and `bfa_defs_svc.h`. Higher-level modules such as `bfad_bsg.c` and lower HAL code use these structs as the wire/image ABI.

Integration role: this header underpins the whole driver/firmware ABI. Many higher-level APIs in the `bfa_*` layer are ultimately marshalling into these message formats and DMA descriptors.

Risks: this is ABI-critical layout code. Endianness-sensitive bitfields (`struct bfi_sge_s`, various packed fields) and packed structs mean compiler/layout assumptions matter. Macros calculating DMA segment counts and tag/offset mappings are fundamental to buffer management. Changing sizes/order here would break firmware communication.

Study notes: read this as a protocol definition, not algorithmic code. The most immediately relevant pieces to the visible subset are IOC/port/flash/diag/PHY/FRU messages and the generic SG/DMA helpers that support BSG passthrough and statistics operations.
