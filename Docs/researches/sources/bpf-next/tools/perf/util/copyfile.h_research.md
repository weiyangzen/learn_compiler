# Research: sources/bpf-next/tools/perf/util/copyfile.h

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/copyfile.h`
- Purpose: header for copyfile helpers.
- Important symbols/config: prototypes for full-file, mode-preserving, namespace-aware, and offset-based copy operations.
- Dependencies: Linux types, `mode_t`, `loff_t`, `struct nsinfo`.
- Integration role: utility surface for other perf modules needing simple copy semantics.
- Risks: return values are raw `0/-1`; callers need errno or context for diagnostics.
- Study notes: no ownership/state hidden here.
