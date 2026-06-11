# Research: sources/bpf-next/include/uapi/linux/poll.h

Source group: `group-003879-88d93267ab35`
Grouped report: `Docs/researches/groups/group-003879-88d93267ab35_research.md`

## `sources/bpf-next/include/uapi/linux/poll.h`
- Purpose/integration: thin UAPI forwarding header for poll-related constants and structs.
- Key symbols/deps: only includes `asm/poll.h`, meaning the effective ABI is architecture-provided.
- Risks/study notes: portability analysis has to continue into the arch header; this file itself contributes no independent constants or layouts.
