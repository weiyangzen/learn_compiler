# Research: sources/bpf-next/scripts/generate_initcall_order.pl

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/generate_initcall_order.pl`
- Purpose: builds a linker script that preserves initcall ordering across objects and archives.
- Important symbols: `find_initcalls()` parses `nm --defined-only` output for `__initcall__...` symbols, extracting module, counter, source line, function name, and initcall level. `generate_initcall_lds()` groups results by level and emits `SECTIONS` clauses.
- Dependencies/config: requires `NM` in the environment and optionally `PARALLELISM`; uses `objtree` to prefix input file paths. Child processing is parallelized with `open(..., '-|')`, `IO::Select`, and `waitpid`.
- Integration role: produces linker-script fragments controlling `.initcall*.init` ordering, with special handling for `con` initcalls.
- Risks/study notes: symbol regexes encode a naming convention; any compiler or macro change that renames initcall sections will break parsing. Archive handling depends on `nm` output boundaries (`path:` lines).
