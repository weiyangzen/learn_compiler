# Research: sources/bpf-next/drivers/misc/mei/mkhi.h

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/mkhi.h`
- Purpose: small protocol header for MKHI messages used by MEI-side firmware services.
- Important symbols: group IDs and commands such as `MKHI_FWCAPS_GROUP_ID`, `MKHI_GEN_GET_FW_VERSION_CMD`, `MKHI_GROUP_ID_GFX`, `MKHI_GFX_MEMORY_READY_CMD_REQ`; packed wire structs `mkhi_msg_hdr`, `mkhi_msg`, `mkhi_fwcaps`, `mkhi_gfx_mem_ready`.
- Dependencies: only Linux integer types; intended to be embedded by other MEI code.
- Integration role: shared protocol definition for modules like `mei_lb.c` and likely other graphics/security flows that talk to firmware over MKHI.
- Risks: packed on-wire structs mean endianness and size assumptions are explicit; callers must fill reserved fields and convert multi-byte members with `cpu_to_le*()` where required.
- Study notes: the GFX group (`0x30`) is the relevant namespace for late binding and graphics-related MEI exchanges in this subset.
