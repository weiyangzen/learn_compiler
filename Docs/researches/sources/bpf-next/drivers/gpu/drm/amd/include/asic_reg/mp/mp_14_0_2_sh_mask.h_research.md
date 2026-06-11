# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_sh_mask.h

Source group: `group-001506-9cf9551ea9ce`
Grouped report: `Docs/researches/groups/group-001506-9cf9551ea9ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_sh_mask.h`
- Purpose: bitfield companion to the 14.0.2 offset map, describing how to interpret values stored in MP1, MPASP, and public firmware-flag registers.
- Important symbols: MP1 still exposes `C2PMSG_0` through `_127` as 32-bit `CONTENT`; `MP1_SMN_PUB_CTRL__LX3_RESET` is the notable new control bit; MPASP has mask entries for a limited message subset plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`; `MP1_CRU1_MP1_FIRMWARE_FLAGS` matches the interrupt-enable layout.
- Dependencies: intended to be used with `mp_14_0_2_offset.h`; driver code will combine register offsets from one header with field masks from this one.
- Integration role: encodes the field-level ABI for SMU message mailboxes, interrupt credit/ack flow, ASP-side message access, and MP1 firmware-state inspection.
- Risks: sparse MPASP coverage means call sites must know exactly which ASP messages exist for this ASIC version; any mismatch between offset and mask generation would be hard to detect at compile time.
- Study notes: compared with 14.0.0, the interesting additions are the ASP register family and `PUB_CTRL/LX3_RESET`; compared with the offset file, the visible MPASP coverage remains selective rather than contiguous.
