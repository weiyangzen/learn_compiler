# Research: sources/bpf-next/samples/damon/wsse.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/damon/wsse.c`
- Purpose: working-set-size estimation sample that periodically sums monitored regions with nonzero access counts.
- Key symbols: `damon_sample_wsse_repeat_call_fn()` computes `wss` from `r->ar.end - r->ar.start`; `damon_sample_wsse_start()` builds a single VADDR target context for `target_pid` and starts a repeating `damon_call()`.
- Dependencies/integration: same DAMON VADDR scaffolding as `prcl.c`, minus any DAMOS action scheme.
- Risks/study notes: no `module_exit`; `target_pidp` is retained without visible release; unlike `prcl.c`, init returns `err`, so startup failure propagates correctly.
