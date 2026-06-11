# Research: sources/bpf-next/tools/testing/selftests/arm64/gcs/gcsstr.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/gcs/gcsstr.S`
- Purpose: minimal binary that enables GCS with write permission and executes a raw `GCSSTR`.
- Important symbols: `_start`, `GCSPR_EL0`, embedded `.inst 0xd91f1c01`.
- Dependencies: raw syscalls only.
- Integration role: instruction smoke test for explicit GCS store permission.
- Risks/study notes: uses hand-coded instruction encoding rather than mnemonic, so it is another binary-tooling compatibility point.
