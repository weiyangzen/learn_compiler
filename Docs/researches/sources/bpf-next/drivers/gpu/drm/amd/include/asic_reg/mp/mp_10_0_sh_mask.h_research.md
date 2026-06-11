# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_sh_mask.h

Source group: `group-001501-c6cdbefdc176`
Grouped report: `Docs/researches/groups/group-001501-c6cdbefdc176_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_sh_mask.h`
- Purpose: bitfield definitions for MP 10.0 registers, covering both SMN-decoded mailbox blocks and additional public/CRU-decoded MP blocks visible in this header.
- Important symbols: all `MP{0,1}_SMN_C2PMSG_*__CONTENT_MASK` fields are full-width `0xFFFFFFFFL`; `MP{0,1}_SMN_IH_CREDIT` splits into `CREDIT_VALUE` and `CLIENT_ID`; `MP{0,1}_SMN_IH_SW_INT` and `_CTRL` define valid/id and trigger/ack fields. Later blocks add `MP0_ACTIVE_FCN_ID`, `MP1_FIRMWARE_FLAGS`, `MP1_P2CMSG_*`, `MP1_P2CMSG_INTEN`, `MP1_P2CMSG_INTSTS`, and public `MP1_FPS_CNT`.
- Dependencies: complements offset headers, but this file spans more address blocks than the visible `mp_10_0_offset.h`, so callers must match the right namespace and register family.
- Integration role: enables field extraction/composition in firmware mailbox paths, interrupt signaling, virtualization context selection (`ACTIVE_FCN_ID`), and MP1 host/firmware message exchange.
- Risks and study notes: the same conceptual interrupt registers use different field naming/layout conventions across blocks (`SW_TRIG_MASK` vs `INT_MASK`, SMN vs public `IH_SW_INT` layout), so copy-paste usage across register families is error-prone; most message registers are opaque 32-bit payload slots with no higher-level semantics in this file.
