# Research: sources/bpf-next/drivers/net/fddi/skfp/h/cmtdef.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/cmtdef.h`
- Purpose/integration: central compile-time constants for CMT/SMT: topology sizing (`NUMPHYS`, `NUMMACS`, `NUMPATHS`), event IDs, state enums, debug macros, timer/event token helpers, and cross-module prototypes.
- Important symbols/deps: `CONCENTRATOR` is inferred from `NUMPHYS > 2`; event classes/events (`EVENT_*`, `EC_*`, `CF_*`, `PC_*`, `RM_*`) define the dispatcher contract; CFM/ECM state numeric values are shared with MIB/state machines; bottom-half prototypes expose virtually the entire subsystem API.
- Risks/study notes: many files depend on exact numeric identity here, especially state numbers and event encodings; several macros change behavior by build (`DEBUG`, `BOOT`, `SBA`, `ESS`, `TAG_MODE`); `MIB2US()` is an approximation integer divide and can matter in timer reasoning.
