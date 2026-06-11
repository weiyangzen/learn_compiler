# Research: sources/bpf-next/kernel/livepatch/transition.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/livepatch/transition.h`
- Purpose/integration: exported transition control declarations for the livepatch subsystem.
- Key symbols/deps: extern `klp_transition_patch` plus init/start/complete/reverse/force APIs.
- Risks/study notes: no policy here, but this header marks the narrow interface between core enable/disable logic and transition engine.
