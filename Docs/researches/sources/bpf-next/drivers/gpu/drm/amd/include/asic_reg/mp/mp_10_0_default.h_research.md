# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_default.h

Source group: `group-001501-c6cdbefdc176`
Grouped report: `Docs/researches/groups/group-001501-c6cdbefdc176_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_default.h`
- Purpose: reset/default-value table for the MP 10.0 SMN-decoded register windows exposed as `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec`.
- Important symbols: `mmMP{0,1}_SMN_C2PMSG_32_DEFAULT` through `_103_DEFAULT` are all `0x00000000`; interrupt-related defaults `mmMP{0,1}_SMN_IH_CREDIT_DEFAULT`, `mmMP{0,1}_SMN_IH_SW_INT_DEFAULT`, `mmMP{0,1}_SMN_IH_SW_INT_CTRL_DEFAULT` are also zero; MP1 additionally has `mmMP1_SMN_FPS_CNT_DEFAULT`.
- Dependencies: meant to pair with the corresponding offset and shift/mask headers so driver code can combine register location, field layout, and reset state.
- Integration role: this is ABI-like metadata for low-level DRM/SMU code that needs known power-on values when validating firmware handshakes, mailbox state, or register programming.
- Risks and study notes: everything visible here defaults to zero, so any semantic differences come entirely from offsets and masks; the file only covers SMN-decoded MP0/MP1 blocks, not the wider public/CRU register surface visible in the mask header.
