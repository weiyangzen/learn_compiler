# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/marked.json

Source group: `group-004452-9b061a9f9954`
Grouped report: `Docs/researches/groups/group-004452-9b061a9f9954_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power8/marked.json`
- Purpose: large POWER8 marked/sampled-event catalog for latency-oriented profiling of a sampled instruction, load, store, or translation event.
- Important symbols/config: almost every family has both occurrence and latency forms, commonly `PM_MRK_*` and `PM_MRK_*_CYC`. Coverage includes branch behavior, cache-source provenance, DERAT/DTLB misses by page size, fabric responses, marked dispatch/issue/finish/complete, and store pipeline timing.
- Dependencies: this catalog assumes marked-instruction support in the PMU; it complements, rather than replaces, the non-marked frontend/cache/memory catalogs.
- Integration role: enables sampled latency attribution instead of just aggregate counting, which is critical for deep performance investigations.
- Risks: the matrix is large and repetitive, so naming or code mismatches are easy to introduce. Many descriptions are minimal and `PublicDescription` is often empty, so the file is harder to audit semantically than the non-marked catalogs.
- Study notes: the strongest pattern is pairing “where data came from” with “how many cycles it took.” That makes this file the latency analogue of the raw source-provenance files.
