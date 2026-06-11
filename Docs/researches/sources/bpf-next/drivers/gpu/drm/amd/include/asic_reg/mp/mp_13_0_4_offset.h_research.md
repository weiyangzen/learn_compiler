# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_4_offset.h

Source group: `group-001504-9336491c6d91`
Grouped report: `Docs/researches/groups/group-001504-9336491c6d91_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_4_offset.h`
- Purpose: versioned register-address header for MP IP `13_0_4`; it maps symbolic register names to numeric offsets and provides a `BASE_IDX` for each register.
- Important symbols: MP0 exposes `regMP0_SMN_C2PMSG_32` through `regMP0_SMN_C2PMSG_127`, then `regMP0_SMN_IH_CREDIT`, `regMP0_SMN_IH_SW_INT`, and `regMP0_SMN_IH_SW_INT_CTRL`; MP1 mirrors that range and additionally includes `regMP1_SMN_FPS_CNT` plus `regMP1_SMN_EXT_SCRATCH0` through `EXT_SCRATCH7`.
- Important configuration detail: every `*_BASE_IDX` in this header is `1`, which is a version-specific addressing parameter that callers must preserve when selecting register access paths.
- Dependencies: this file pairs naturally with the same-version mask header in the prompt, `mp_13_0_4_sh_mask.h`; by itself it only names addresses, not field layouts.
- Integration role: it anchors the register map for mailbox traffic and SMU-side scratch/interrupt state. Other low-level DRM/AMDGPU code can key off these constants instead of embedding raw offsets.
- Risks: version skew is the main hazard. The offset set is not identical to `13_0_5`, and even the `BASE_IDX` convention changes there; reusing the wrong version header would silently target the wrong addressing scheme.
- Study notes: MP0 covers offsets `0x0060` to `0x00c3`; MP1 starts at `0x0260` and extends to `0x0347`. The layout is highly regular, suggesting consumers can treat the C2PMSG window as a contiguous mailbox register bank.
