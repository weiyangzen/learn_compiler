# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_offset.h

Source group: `group-001506-9cf9551ea9ce`
Grouped report: `Docs/researches/groups/group-001506-9cf9551ea9ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_offset.h`
- Purpose: auto-generated register address map for MP 14.0.2, assigning symbolic `reg...` offsets plus `BASE_IDX` selectors for several address blocks.
- Important symbols/configuration: full `regMP1_SMN_C2PMSG_0` through `_127` range at SMN base index `1`; `regMP1_SMN_IH_CREDIT`, `regMP1_SMN_IH_SW_INT`, `regMP1_SMN_IH_SW_INT_CTRL`, `regMP1_SMN_FPS_CNT`, `regMP1_SMN_PUB_CTRL`, and `regMP1_SMN_EXT_SCRATCH0` through `_31`; MPASP has a smaller visible message subset at base index `0`; `regMP1_CRU1_MP1_FIRMWARE_FLAGS` sits in MMIO public space with base index `7`.
- Dependencies: consumed with the matching `_sh_mask.h` header and the driver’s register read/write helpers; comments expose address-block boundaries and base addresses but no access logic.
- Integration role: this is the coordinate system the driver uses to reach SMU MP1, MPASP, and public firmware-flag registers on 14.0.2 parts.
- Risks: correctness is entirely version-sensitive; mixing these offsets with another generation’s masks or base-index tables would target the wrong hardware path. A visible anomaly is `regMPASP_SMN_C2PMSG_119_BASE_IDX` appearing without a matching `regMPASP_SMN_C2PMSG_119` define in the provided text.
- Study notes: the main deltas from 14.0.0-visible material are the added `PUB_CTRL` register and the explicit MPASP block, which suggests a split control plane between MP1 and ASP firmware endpoints.
