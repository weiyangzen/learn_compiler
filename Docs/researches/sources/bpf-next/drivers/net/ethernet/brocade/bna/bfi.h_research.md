# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi.h

Source group: `group-002420-2873071dbebe`
Grouped report: `Docs/researches/groups/group-002420-2873071dbebe_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bfi.h`
- Purpose: core firmware interface ABI shared across IOC, MSGQ, flash, and other modules. This is the protocol contract between driver and firmware.
- Important symbols/configuration: `struct bfi_mhdr` and `struct bfi_msgq_mhdr` are the two message header formats; `enum bfi_mclass` namespaces message classes; IOC-specific enums/structs define ASIC generation/mode, firmware image headers, heartbeat/control messages, and `enum bfi_ioc_state`; MSGQ and flash request/response structs define packed on-wire layouts.
- Dependencies/integration: consumed directly by `bfa_ioc_ct.c`, `bfa_msgq.c`, `bfi_cna.h`, `bfi_enet.h`, and `bna_enet.c`. Helpers like `bfi_h2i_set`, `bfi_i2h_set`, and `BFA_I2HM()` centralize opcode/header construction.
- Risks/study notes: ABI is extremely endian- and packing-sensitive. Mixing `bfi_mhdr` vs `bfi_msgq_mhdr` incorrectly would break firmware parsing, and many size constants (`BFI_MBMSG_SZ`, entry sizes, copy size) constrain higher-level logic.
