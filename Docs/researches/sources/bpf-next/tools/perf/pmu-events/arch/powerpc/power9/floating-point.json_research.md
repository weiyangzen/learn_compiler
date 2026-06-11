# Research: sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/floating-point.json

Source group: `group-004454-fee76406adb2`
Grouped report: `Docs/researches/groups/group-004454-fee76406adb2_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/powerpc/power9/floating-point.json`
Purpose: despite the filename, this file is a very small mixed bag rather than a broad FP catalog. It contains one marked-load latency event, one memory-threshold control event, one radix page-walk-cache event, one flush event, one marked DERAT page-size event, and one threshold-status event.

Important symbols: `PM_MRK_DATA_FROM_L2_DISP_CONFLICT_LDHITST_CYC`, `PM_MEM_LOC_THRESH_IFU`, `PM_RADIX_PWC_L2_PDE_FROM_L2`, `PM_FLUSH_COMPLETION`, `PM_MRK_DERAT_MISS_64K`, `PM_THRESH_NOT_MET`. Dependencies are mostly by exact event-name reuse in metric expressions or perf event resolution logic; there is no local formula layer here.

Integration role: acts as a supplemental category file, not a standalone floating-point definition set. The visible content suggests the directory’s category files may be assembled for discoverability rather than strict topic purity.

Risks: the filename is misleading if used for automated grouping; sparse content means consumers expecting comprehensive FP coverage will miss many relevant events defined elsewhere (`marked.json`, `other.json`, `pipeline.json`).

Study notes: this file is best treated as a residue bucket for a few specialized Power9 counters. Its most interesting visible item is the radix PDE page-walk-cache reload event, which ties floating-point-era labeling back into translation analysis.
