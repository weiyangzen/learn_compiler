# Research: sources/bpf-next/scripts/dtc/srcpos.c

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/srcpos.c`
- Purpose: tracks source file stack, include search paths, dependency output, and token/node source coordinates for parser diagnostics.
- Important symbols/configuration: `search_path_head/tail`; recursion guard `MAX_SRCFILE_DEPTH`; `srcfile_push()/pop()` manage include stack; `srcpos_update()` advances line/column counters from consumed text; `srcpos_string*()` format locations; `srcpos_set_line()` handles cpp-style line remapping.
- Dependencies: `dtc.h`, `srcpos.h`, stdio, and utility allocation/path helpers from `util.h`.
- Integration role: parser and pretty-printer annotation infrastructure. It also feeds dependency-file generation through `depfile` and escaped path emission.
- Risks and study notes: `srcfile_pop()` intentionally leaks `srcfile_state` because locations may still reference it; `shorten_to_initial_path()` computes relative-like display strings based on the first input path; include resolution searches current source directory first, then explicit search paths.
