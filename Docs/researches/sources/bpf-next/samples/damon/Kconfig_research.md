# Research: sources/bpf-next/samples/damon/Kconfig

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/damon/Kconfig`
- Purpose: Kconfig menu defining three DAMON sample modules.
- Key config: `SAMPLE_DAMON_WSSE` and `SAMPLE_DAMON_PRCL` require `DAMON && DAMON_VADDR`; `SAMPLE_DAMON_MTIER` requires `DAMON && DAMON_PADDR`.
- Integration: drives which objects from `samples/damon/Makefile` are built.
- Risks/study notes: help text reveals intended scenarios and assumptions, including a two-node NUMA topology for `MTIER`; there are minor text typos only.
