# Research: sources/bpf-next/tools/sched/root_domains_dump.py

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched/root_domains_dump.py`
Another `drgn` inspector that deduplicates root domains by address and prints each unique domain seen through `rq.rd`, marking `def_root_domain` specially. It reports the originating CPU plus two cpumask-derived fields, but both `Span` and `Online` are printed from `root_domain.span[0]`, so the “Online” line appears to duplicate span rather than a distinct online mask. Dependencies mirror the other `drgn` scripts. Risk: likely output bug or placeholder naming mismatch, plus sensitivity to scheduler struct evolution.
