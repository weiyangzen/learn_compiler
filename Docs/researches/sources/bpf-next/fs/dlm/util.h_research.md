# Research: sources/bpf-next/fs/dlm/util.h

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/util.h`
- Purpose: declarations for errno translation helpers.
- Important symbols: `to_dlm_errno()`, `from_dlm_errno()`.
- Dependencies: none in-file.
- Integration role: shared by code that serializes/deserializes DLM status/error fields.
- Risks: none in-file.
- Study notes: very small header, but protocol-significant.
