# Research: sources/binutils-gdb/config-ml.in

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/config-ml.in`
Purpose: configure-script fragment that adds multilib recursion and Makefile rewriting support. Key symbols/config: `scan_arguments`, `enable_multilib` gate, `ml_toplevel_p` detection, `multidirs` discovery via `${CC-gcc} --print-multi-lib`, target-specific multidir filtering, injected `multi-do`/`multi-clean` rules, `sed` rewrites of `TOP`/`MULTI*` vars, and recursive sub-configure logic. Integration/deps: depends on Autoconf variables, POSIX shell utilities, compiler multilib reporting, and top-level configure conventions. Risks/study: heavy `eval`, shell quoting, and in-place Makefile edits make it fragile; it is best studied as build-orchestration logic rather than as ordinary application code.
