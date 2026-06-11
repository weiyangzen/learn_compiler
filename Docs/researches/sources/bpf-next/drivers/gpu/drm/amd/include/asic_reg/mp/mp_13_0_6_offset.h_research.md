# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_offset.h

Source group: `group-001505-a830b96f16ac`
Grouped report: `Docs/researches/groups/group-001505-a830b96f16ac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_offset.h`
- Purpose: generated register-offset map for AMD MP/SMU IP revision `13.0.6`. It names SMN-addressable registers as preprocessor macros, split by address block.
- Important symbols:
  - `regMP0_SMN_C2PMSG_32`..`103` and `regMP1_SMN_C2PMSG_32`..`127`: mailbox/message registers.
  - `regMP0/1_SMN_IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`: interrupt-handler credit/software-interrupt registers.
  - MP1-only extras: `regMP1_SMN_FPS_CNT`, `regMP1_SMN_PUB_CTRL`, `regMP1_SMN_EXT_SCRATCH0`..`31` with `EXT_SCRATCH9` notably absent.
  - `regMP1_FIRMWARE_FLAGS` in a separate public/CRU block at `0xbee00a`.
  - Every register also gets a `*_BASE_IDX`, all `0` in this file.
- Dependencies: pure macro header; practical use depends on code elsewhere that performs MMIO/SMN access and on the matching `mp_13_0_6_sh_mask.h` for field extraction.
- Integration role: this is the address side of the MP programming ABI for this ASIC step. Driver code can stay symbolic instead of hardcoding numeric offsets.
- Risks:
  - Strong revision coupling: offsets must match exactly with MP `13.0.6`; reusing with another stepping is unsafe.
  - MP0 and MP1 are not symmetric; consumers must not assume identical mailbox/scratch coverage.
  - Sparse scratch numbering can cause off-by-one mistakes during loops or table generation.
- Study notes: the file is clearly auto-generated from register specs; most value lies in the layout differences between MP0 vs MP1 and in the high, out-of-band `FIRMWARE_FLAGS` address.
