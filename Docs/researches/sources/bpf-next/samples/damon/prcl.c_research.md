# Research: sources/bpf-next/samples/damon/prcl.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/damon/prcl.c`
- Purpose: proactive reclamation sample that monitors one process’s virtual address space and pages out cold regions.
- Key symbols: `target_pid` and `enabled` are module parameters; `damon_sample_prcl_start()` creates a VADDR context, attaches a target PID, installs a `DAMOS_PAGEOUT` scheme for zero-access, aged regions, and starts periodic `damon_call()` reporting.
- Dependencies/integration: built around DAMON VADDR ops, `find_get_pid()`, and DAMOS pageout actions.
- Risks/study notes: like `mtier.c`, there is no `module_exit`; `target_pidp` is acquired but never explicitly released in visible code; init returns `0` even if start failed after toggling `enabled`, so load errors can be hidden.
