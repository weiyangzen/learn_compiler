# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/npc.h

Source group: `group-002534-f82514dade2a`
Grouped report: `Docs/researches/groups/group-002534-f82514dade2a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/npc.h`

- Purpose: shared header for the NPC parser/classifier block, not MCS-specific but relevant to adjacent packet parsing and classification contracts in the AF stack.
- Important symbols/configuration: it defines layer IDs (`NPC_LID_*`), parser ltypes for LA-LH, packet kinds (`npc_pkind_type`), key-field enums used by MCAM extraction, KPU profile/CAM/action structs, RX/TX action encodings, and packed firmware/profile container formats such as `npc_mcam_kex` and `npc_kpu_profile_fwdata`.
- Dependencies: visible macros expect other RVU/NPC register macros and types (`rvu_write64`, `NPC_AF_*`, `flow_msg`, `NPC_MAX_*`, `MKEX_NAME_LEN`) from headers not shown here.
- Integration role: this file describes the ABI-sensitive parser/key-extraction model that the AF driver uses for flow classification. For MCS research, it is useful as neighboring context because MCS FlowID/port parsing features likely coexist with NPC parser assumptions, but no direct MCS call sites are visible in this prompt.
- Risks: many comments explicitly warn that enum ordering and bit patterns are semantically significant for length checking, checksum validation, RSS flow-tag behavior, and firmware compatibility. The packed structs and endian-dependent bitfields are layout-sensitive; accidental reordering is a compatibility break, not just a refactor.
- Study notes: the file is best read as hardware contract, not ordinary C API. The comments are unusually important here because they encode non-obvious invariants that the compiler cannot enforce.
