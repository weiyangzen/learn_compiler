# Research: sources/bpf-next/tools/testing/selftests/exec/binfmt_script.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/exec/binfmt_script.py`
Purpose: TAP-emitting Python test for script interpreter (`#!`) parsing edge cases around `BINPRM_BUF_SIZE` truncation and whitespace/newline handling. Important symbols: `SIZE=256` tracks current `BINPRM_BUF_SIZE`; `test()` synthesizes interpreter paths of controlled length/content, writes both interpreter and script, executes, and classifies success/failure; test matrix includes exact-boundary, overflow, whitespace-only, missing-newline, and long valid cases. Dependencies: local filesystem, `/usr/bin/perl`, shell execution, `getconf NAME_MAX`. Integration role: regression test for `load_script` path truncation semantics in exec. Risks/study notes: exact expectations encode current kernel behavior tightly; some cases accept success solely by matching emitted interpreter text.
