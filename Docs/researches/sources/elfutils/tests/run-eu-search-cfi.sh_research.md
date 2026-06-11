# Research: sources/elfutils/tests/run-eu-search-cfi.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-eu-search-cfi.sh`
- Purpose/integration: thread-safety regression for parallelized CFI searching. It gates on `check_thread_safety_enabled`, loads multiple architecture corpora, and runs the `eu_search_cfi` helper on each.
- Risks/study notes: exit-code only and inherently non-deterministic because it is looking for races. The unavailable `thread-safety-subr.sh` likely decides whether the environment can meaningfully run this.
