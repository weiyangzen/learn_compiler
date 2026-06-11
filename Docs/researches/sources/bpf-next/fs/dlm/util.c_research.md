# Research: sources/bpf-next/fs/dlm/util.c

Source group: `group-003561-5d36c1d0d020`
Grouped report: `Docs/researches/groups/group-003561-5d36c1d0d020_research.md`

## `sources/bpf-next/fs/dlm/util.c`
- Purpose: normalizes selected errno values for stable on-wire encoding across architectures.
- Important symbols: fixed wire errno constants like `DLM_ERRNO_EDEADLK`, `to_dlm_errno()`, `from_dlm_errno()`.
- Dependencies: standard errno values; included by recovery/comms code that serializes status.
- Integration role: preserves protocol compatibility where Linux errno numbers differ by architecture for higher values.
- Risks: only a subset of errnos is normalized; unknown values pass through unchanged, so callers must know whether raw passthrough is safe on the wire.
- Study notes: this is ABI-relevant for any DLM message carrying errno semantics.
