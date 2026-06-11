# Research: sources/bpf-next/include/dt-bindings/nvmem/microchip,sama7g5-otpc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/nvmem/microchip,sama7g5-otpc.h`
Purpose: helper macro for SAMA7G5 OTPC NVMEM packet addressing. Important symbols: `OTP_PKT(id)` multiplying the logical packet ID by 4. Dependencies/integration: used by NVMEM cell definitions where the provider exposes a stride of 4 bytes. Risks/study notes: the comment is the key contract here; callers must supply packet IDs, not byte offsets.
