# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_sh_mask.h

Source group: `group-001503-6feb3dbd22fa`
Grouped report: `Docs/researches/groups/group-001503-6feb3dbd22fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_sh_mask.h`
Purpose: field-mask companion for MP/SMU IP version `13.0.0`. It defines bit positions and masks for the registers whose offsets live in the matching `mp_13_0_0_offset.h`.

Important symbols/configuration: `MP0_SMN_C2PMSG_32..103` and `MP1_SMN_C2PMSG_32..127` are all full-width `CONTENT` payloads. Structured control registers include `*_IH_CREDIT`, `*_IH_SW_INT`, and `*_IH_SW_INT_CTRL` with the same layout pattern as the `12.0.0` file. `MP1_SMN_FPS_CNT` is a full-width counter. `MP1_SMN_PUB_CTRL` has a single visible `LX3_RESET` bit. `MP1_SMN_EXT_SCRATCH0..31` entries expose full-width `DATA` fields for firmware scratch space; the visible set again omits `EXT_SCRATCH9`. `MP1_FIRMWARE_FLAGS` and `MPIO_FIRMWARE_FLAGS` both define `INTERRUPTS_ENABLED` plus a `RESERVED` remainder mask.

Dependencies/integration role: used by low-level AMDGPU register access code alongside the offset header for the same IP version. The split between `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp1Pub_CruDec`, and `mp_SmuMpIOPub_CruDec` makes the access path explicit.

Risks: there is no type safety; callers must manually mask and shift correctly. Because many registers are simple 32-bit payloads, it is easy to over-assume semantics that are not encoded here. Cross-version reuse is especially dangerous because `13.0.0` visibly adds fields and ranges not present in other variants.

Study notes: this header’s value is mostly in the smaller set of control/status registers; the mailbox and scratch registers are intentionally opaque. `MP1_FIRMWARE_FLAGS` and `MPIO_FIRMWARE_FLAGS` share the same visible layout even though they belong to different address blocks.
