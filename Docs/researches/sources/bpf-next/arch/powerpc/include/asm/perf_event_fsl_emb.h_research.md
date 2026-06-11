# Research: sources/bpf-next/arch/powerpc/include/asm/perf_event_fsl_emb.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/perf_event_fsl_emb.h`
- Purpose: Freescale embedded PMU description API.
- Important symbols/config: `MAX_HWEVENTS=6`, event flag bits, `struct fsl_emb_pmu` with event translation/generic/cache-event tables, and `register_fsl_emb_pmu()`.
- Dependencies/integration: plugs Freescale embedded PMUs into the generic perf backend.
- Risks/study notes: restricted-event support is expressed only as a contiguous low-counter range, which is simple but constraining.
