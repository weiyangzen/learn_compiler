# Research: sources/bpf-next/include/asm-generic/emergency-restart.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/emergency-restart.h`
- Purpose: generic emergency restart hook.
- Key symbols: `machine_emergency_restart()` forwarding to `machine_restart(NULL)`.
- Dependencies/integration: used by panic/reboot code paths when a fast restart is needed.
- Risks/study notes: relies entirely on `machine_restart()` semantics; no stronger guarantees are added.
