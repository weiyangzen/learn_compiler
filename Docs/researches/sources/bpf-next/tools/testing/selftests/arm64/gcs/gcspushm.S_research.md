# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/gcspushm.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcspushm.S`
- Purpose: minimal binary that enables GCS with push permission and executes `GCSPUSHM`/`GCSPOPM`.
- Important symbols: `_start`, direct prctl setup, raw `sys`/`sysl` instructions.
- Dependencies: raw syscalls only.
- Integration role: instruction smoke test proving push permission gates the push/pop maintenance instructions.
- Risks/study notes: returns `KSFT_SKIP` if permission enablement fails, so failure to configure environment is not treated as a hard test failure.
