# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_5_0_sh_mask.h

Source group: `group-001502-021983449132`
Grouped report: `Docs/researches/groups/group-001502-021983449132_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_5_0_sh_mask.h`
- Purpose: bitfield masks/shifts for the `mp_11_5_0` register set. It covers SMN-decoded MP0/MP1 fields plus a separate MP1 public/CRU register block.
- Important symbols: `MP0_SMN_C2PMSG_32..103` and `MP1_SMN_C2PMSG_32..103` are all full-width payload registers. Structured SMN fields exist for `MP*_SMN_IH_CREDIT`, `*_IH_SW_INT`, `*_IH_SW_INT_CTRL`, `MP1_SMN_FPS_CNT`, and `MP1_SMN_EXT_SCRATCH0..7`. A separate `mp_SmuMp1Pub_CruDec` section defines `MP1_CRU1_MP1_FIRMWARE_FLAGS`, `PUB_SCRATCH0..3`, `C2PMSG_0..103`, `P2CMSG_*`, `P2SMSG_*`, `S2PMSG_0`, interrupt enable/status, `IH_*`, `FPS_CNT`, and `EXT_SCRATCH0..7`.
- Dependencies/configuration: meant to pair with offset headers for the same IP version. The split between `MP1_SMN_*` and `MP1_CRU1_MP1_*` is a visible interface boundary in this file.
- Integration role: enables field-safe access to both SMN mailbox/control registers and a broader MP1 public/CRU mailbox interface, including firmware flags and host-to-firmware interrupt plumbing.
- Risks: there is visible coverage skew versus the companion offset file: offsets define `mmMP1_SMN_C2PMSG_104..127`, but this mask header stops at `MP1_SMN_C2PMSG_103`. Also, naming duplication between `MP1_SMN_*` and `MP1_CRU1_MP1_*` can easily cause a caller to pick the wrong register family.
- Study notes: most mailbox fields are unstructured 32-bit values; the operationally meaningful fields are the interrupt-related masks and firmware/control flags. When tracing code, first determine whether it talks to the SMN block or the CRU/public block.
