# Research: sources/bpf-next/drivers/net/fddi/skfp/h/smtstate.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/smtstate.h`
- Purpose/integration: shared symbolic state definitions for SMT state machines and exported snapshot structs for PCM state reporting.
- Important symbols/deps: under non-`KERNEL` builds it defines numeric PCM/CFM/ECM/RMT states and modes; always defines `struct pcm_state` and `struct smt_state` used by state-query interfaces.
- Risks/study notes: `cfm.c`/`ecm.c` include this with `KERNEL` defined, so they rely on state values from `cmtdef.h` instead; the dual-source state definitions mean readers must track which header provides the active numeric values in a given compilation path.
