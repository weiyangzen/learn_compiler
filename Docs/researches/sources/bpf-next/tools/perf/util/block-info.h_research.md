# Research: sources/bpf-next/tools/perf/util/block-info.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/block-info.h`
- Purpose: declares the data model and public APIs for block-level report generation.
- Important symbols: `struct block_info`, `struct block_fmt`, `struct block_report`, column index enum `PERF_HPP_REPORT__BLOCK_*`, and APIs for report creation/freeing/browsing.
- Dependencies/integration: bridges annotation-derived block data into generic hist/HPP/UI subsystems.
- Risks/study notes: `struct block_info` stores raw pointers (`sym`, `br_cntr`, `evsel`) and therefore depends on surrounding object lifetimes remaining valid during report browsing.
