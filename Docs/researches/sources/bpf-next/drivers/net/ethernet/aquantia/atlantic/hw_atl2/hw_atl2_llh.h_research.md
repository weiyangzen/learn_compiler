# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_llh.h`
Purpose/symbols: Public prototypes for ATL2 LLH helpers, including RSS, RPF tags, TX scheduler controls, ART programming, and firmware shared-buffer/boot-register access.
Dependencies/integration: Bridges higher ATL2 logic to the register-level implementation in `hw_atl2_llh.c`.
Risks/study notes: Mostly declarative; useful as the concise inventory of hardware touchpoints exposed to the rest of the ATL2 stack.
