# Research: sources/bpf-next/fs/nfsd/current_stateid.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/current_stateid.h`
- Purpose: Header declaring helpers for maintaining the “current stateid” during NFSv4 compound processing.
- Important symbols/configuration: Declares setters for open/lock/close/downgrade stateids and getters for operations like `READ`, `WRITE`, `SETATTR`, `LOCKU`, `FREE_STATEID`, and `DELEGRETURN`; also `clear_current_stateid`.
- Dependencies/integration: Used by NFSD NFSv4 compound state machinery and XDR op unions.
- Risks/study notes: This header shows NFSD tracks per-compound implicit stateid flow, but implementation and validation rules are outside the visible subset.
