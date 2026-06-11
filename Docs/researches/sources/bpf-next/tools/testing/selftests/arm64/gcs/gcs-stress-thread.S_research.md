# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-stress-thread.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcs-stress-thread.S`
- Purpose: standalone thread/process that enables GCS then loops with recursion and syscalls to stress shadow-stack save/restore and migration.
- Important symbols: `_start`, `recurse1/recurse2`, `segv_handler`, `setsignal`, direct `PR_SET_SHADOW_STACK_STATUS`.
- Dependencies: raw syscalls only; defines its own print and signal helpers locally.
- Integration role: worker binary for `gcs-stress.c`.
- Risks/study notes: alternates two recursion trees to vary GCS contents; SIGSEGV handler disables GCS before logging to avoid recursive faults; good low-level reference for GCS-specific signal triage (`SEGV_CPERR`).
