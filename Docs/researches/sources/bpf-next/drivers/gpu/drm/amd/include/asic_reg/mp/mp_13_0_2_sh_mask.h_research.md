# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_sh_mask.h

Source group: `group-001504-9336491c6d91`
Grouped report: `Docs/researches/groups/group-001504-9336491c6d91_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_sh_mask.h`
- Purpose: versioned register field-definition header for the AMD MP/SMU block; it provides `__SHIFT` and `__MASK` macros for decoding or composing 32-bit register values.
- Important symbols: `MP0_SMN_C2PMSG_32` through `MP0_SMN_C2PMSG_109` and `MP1_SMN_C2PMSG_32` through `MP1_SMN_C2PMSG_127` are all exposed as full-width `CONTENT` fields; `MP0_SMN_C2PMSG_126` is the notable structured register with individual boot/error bits, `SOCKET_ID`, `AID_ID`, `HBM_ID`, and `BOOT_STATUS`.
- Important symbols: interrupt-handling fields are defined for both MP0 and MP1 via `*_IH_CREDIT`, `*_IH_SW_INT`, and `*_IH_SW_INT_CTRL`; MP1 additionally exposes `MP1_FIRMWARE_FLAGS`, `MP1_SMN_FPS_CNT`, and `MP1_SMN_EXT_SCRATCH0` through `EXT_SCRATCH7`.
- Dependencies: this file is standalone except for normal C preprocessing; it is meant to be consumed by low-level register access code that already knows the matching register offsets for IP version `13_0_2`.
- Integration role: this is ABI-adjacent hardware description data. Driver code can stay symbolic instead of hardcoding bit positions, which matters for firmware message passing, boot-status inspection, and SMU interrupt coordination.
- Risks: the large number of identical `CONTENT` macros offers little semantic guidance, so correctness depends on callers knowing message meaning elsewhere; `MP0_SMN_C2PMSG_126` is easy to misuse because it mixes multiple one-bit error flags with small ID fields and a high-bit boot flag.
- Study notes: MP0 and MP1 mostly mirror each other, but MP0 has the richer decoded `C2PMSG_126` definition while MP1 mostly keeps opaque message payloads; the header appears aimed at mailbox-style SMU communication plus a small interrupt/scratch register set.
