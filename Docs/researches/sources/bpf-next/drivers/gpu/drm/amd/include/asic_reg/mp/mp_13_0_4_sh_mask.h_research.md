# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_4_sh_mask.h

Source group: `group-001504-9336491c6d91`
Grouped report: `Docs/researches/groups/group-001504-9336491c6d91_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_4_sh_mask.h`
- Purpose: field mask/shift companion for MP IP `13_0_4`; it defines how to interpret the raw register values whose offsets are declared in `mp_13_0_4_offset.h`.
- Important symbols: almost all `MP0_SMN_C2PMSG_*` and `MP1_SMN_C2PMSG_*` entries are simple full-register `CONTENT` fields; interrupt-related registers define narrow fields such as `CREDIT_VALUE`, `CLIENT_ID`, software-interrupt `ID`, `VALID`, `INT_MASK`, and `INT_ACK`.
- Important symbols: MP1 also defines masks for `MP1_SMN_FPS_CNT` and `MP1_SMN_EXT_SCRATCH0` through `EXT_SCRATCH7`; unlike `13_0_2`, there is no decoded `MP0_SMN_C2PMSG_126` boot/error bitfield here.
- Dependencies: meant to be used alongside the visible `mp_13_0_4_offset.h`; there are no functions, types, or local includes.
- Integration role: provides the symbolic bitfield contract for mailbox payloads and interrupt-control registers in this IP revision.
- Risks: compared with `13_0_2`, this header removes explicit semantic decoding for MP0 message register `126`; callers that relied on named boot/error bits would need another source of truth. As with all raw-mask headers, there is no type safety around shifts, widths, or register/version pairing.
- Study notes: the header is mostly mechanical and repetitive, so the highest-value areas to inspect are the few nontrivial fields: `IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`, `FPS_CNT`, and the scratch registers.
