# Research: sources/bpf-next/drivers/scsi/megaraid/mbox_defs.h

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/mbox_defs.h`
- Purpose: mailbox-protocol definition header for the unified MegaRAID mailbox driver stack.
- Important symbols/config: firmware opcodes (`MBOXCMD_*`, `FC_NEW_CONFIG`, `SUPPORT_EXT_CDB`, clustering and BIOS commands), state enums (`PDRV_*`, `RDRV_*`), geometry/limits (`MAX_LOGICAL_DRIVES_*`, `MBOX_MAX_PHYSICAL_DRIVES`, span depths), and packed firmware data structures such as `mbox_t`, `mbox64_t`, `mraid_passthru_t`, `mraid_epassthru_t`, inquiry/product/config structs, disk array layouts, and SG formats `mbox_sgl32`/`mbox_sgl64`.
- Dependencies: only `linux/types.h`; this is intentionally a low-level protocol/layout header.
- Integration role: shared binary contract used by both the mailbox transport (`megaraid_mbox.c/.h`) and management/ioctl code (`megaraid_ioctl.h`, `megaraid_mm.h`), replacing many definitions that also exist in the older top-level `megaraid.h`.
- Risks: protocol duplication with the old header can diverge; bitfield-packed structs remain ABI-sensitive; comments note some undocumented semantics such as `cd_rom`, so some fields are carried forward without clear behavioral documentation.
- Study notes: use this file as the authoritative on-wire layout reference for the newer mailbox subtree. The best entry points are `mbox_t`, `mraid_passthru_t`, `mraid_inquiry3_t`, and `struct private_bios_data`.
