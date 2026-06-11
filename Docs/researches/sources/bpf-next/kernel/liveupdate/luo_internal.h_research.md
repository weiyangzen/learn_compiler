# Research: sources/bpf-next/kernel/liveupdate/luo_internal.h

Source group: `group-003919-b36decb156e0`
Grouped report: `Docs/researches/groups/group-003919-b36decb156e0_research.md`

## `sources/bpf-next/kernel/liveupdate/luo_internal.h`
- Purpose/integration: private LUO header defining shared utility types, panic-on-restore-failure policy, and cross-module function prototypes.
- Key symbols/deps: `struct luo_ucmd`, `luo_ucmd_respond()`, `luo_restore_fail`, `struct luo_file_set`, `struct luo_session`, plus declarations for session/file/FLB internals.
- Risks/study notes: `luo_restore_fail` hardwires deserialization failure policy to `panic()`, making LUO intentionally fail-stop rather than attempt partial recovery.
