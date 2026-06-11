# Research: sources/bpf-next/include/dt-bindings/reset/stericsson,db8500-prcc-reset.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/stericsson,db8500-prcc-reset.h`
Purpose: DB8500 PRCC reset binding modeling several PRCC blocks and per-block reset bits. Important symbols include block selectors `DB8500_PRCC_1/2/3/6` and local reset indices inside each block. Dependencies/integration: callers need both PRCC block number and bit index, not just the local reset ID. Risks/study notes: there is one obvious naming inconsistency: `DB8500_PRCC_1_RESET_PER_MSP2` appears under PRCC 2 comments, so consumers must follow actual macro names, not comment placement alone.
