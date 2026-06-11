# Research: sources/bpf-next/tools/perf/pmu-events/models.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/pmu-events/models.py`
- Purpose: maps arch/cpuid inputs to model directory names by scanning `mapfile.csv`.
- Important symbols: nested helpers `find_archs`, `find_mapfiles`, `find_cpuids`; `main()` prints a comma-separated model list.
- Dependencies: `argparse`, `csv`, `os`, `re`; relies on mapfile row format where column 0 is cpuid regex and column 2 is model path.
- Integration role: small build/helper utility for selecting model subsets for other PMU-event generation scripts.
- Risks: regex translation is minimal (`[[:xdigit:]]` only); returns duplicates if multiple regexes match; no deduplication or stable sort beyond scan order.
- Study notes: behavior is intentionally simple and mapfile-driven, so model resolution logic lives in data rather than code.
