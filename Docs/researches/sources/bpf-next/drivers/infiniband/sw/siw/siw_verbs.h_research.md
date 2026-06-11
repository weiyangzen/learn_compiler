# Research: sources/bpf-next/drivers/infiniband/sw/siw/siw_verbs.h

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/sw/siw/siw_verbs.h`
- Purpose: declarations for the SIW verbs layer plus a small SGL copy helper.
- Important symbols/configuration: `siw_copy_sgl()` mirrors `ib_sge` into internal `siw_sge`; the rest are prototypes for all verbs/event entry points.
- Dependencies/integration: includes both `siw.h` and `siw_cm.h`, so it is the main cross-subsystem declaration header for verbs-facing implementation files.
- Risks: minimal logic here; note duplicate `siw_query_port` prototype, which is harmless but slightly noisy.
- Study notes: useful as an index of supported verbs operations and event helpers.
