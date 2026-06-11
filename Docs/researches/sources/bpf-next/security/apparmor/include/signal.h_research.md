# Research: sources/bpf-next/security/apparmor/include/signal.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/signal.h`
Purpose: shared signal mediation constants.

Important symbols/configuration: `SIGUNKNOWN`, `MAXMAPPED_SIG`, `MAXMAPPED_SIGNAME`, and `SIGRT_BASE`.

Dependencies/integration: consumed by signal mapping/audit code and by `sig_names.h`.

Risks: duplicated `SIGUNKNOWN`/`MAXMAPPED_SIG` definitions also exist in `ipc.h`; they must stay aligned.

Study notes: realtime signals are represented as `SIGRT_BASE + offset`.
