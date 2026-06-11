# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_5_sh_mask.h

Source group: `group-001504-9336491c6d91`
Grouped report: `Docs/researches/groups/group-001504-9336491c6d91_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_5_sh_mask.h`
- Purpose: field-definition companion for the `13_0_5` MP register map; it defines masks and shifts for mailbox, interrupt, scratch, FPS, and firmware-flag registers.
- Important symbols: all visible `MP0_SMN_C2PMSG_*` and `MP1_SMN_C2PMSG_*` macros expose full-width `CONTENT`; structured fields remain limited to `*_IH_CREDIT`, `*_IH_SW_INT`, `*_IH_SW_INT_CTRL`, and `MP1_FIRMWARE_FLAGS`.
- Important symbols: `MP1_SMN_EXT_SCRATCH0` through `EXT_SCRATCH31` each expose a full-width `DATA` field, matching the larger scratch window added in the offset header; `MP1_FIRMWARE_FLAGS` exposes `INTERRUPTS_ENABLED` plus a large reserved remainder.
- Dependencies: designed to be used with `mp_13_0_5_offset.h`; no code, types, or local includes appear here.
- Integration role: formalizes the bitfield ABI for low-level SMU/MP communication on this revision, especially for software interrupt control and firmware-visible scratch storage.
- Risks: almost every mailbox and scratch register is modeled as an opaque 32-bit payload, so semantic misuse cannot be caught here. The reserved portion of `MP1_FIRMWARE_FLAGS` should be treated carefully because the header gives no write-policy hints.
- Study notes: compared with `13_0_4`, the main visible evolution is breadth rather than field complexity: same simple mailbox model, but more scratch registers and an explicit firmware-flags block.
