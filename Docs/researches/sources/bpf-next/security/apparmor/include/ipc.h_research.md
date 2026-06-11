# Research: sources/bpf-next/security/apparmor/include/ipc.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/ipc.h`
Purpose: minimal IPC mediation API for signals.

Important symbols/configuration: exports `aa_may_signal()` plus signal mapping bounds `SIGUNKNOWN` and `MAXMAPPED_SIG`.

Dependencies/integration: used by domain/ptrace/task paths that need signal mediation.

Risks: duplicated signal constants also appear in `signal.h`; consistency matters.

Study notes: the actual signal mediation logic lives in `ipc.c`.
