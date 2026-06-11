# Research: sources/bpf-next/scripts/clang-tools/run-clang-tools.py

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/clang-tools/run-clang-tools.py`
- Purpose: runs `clang-tidy` or clang static analyzer over a compilation database in parallel.
- Important symbols/config: CLI `type` selects default check sets; `-checks` overrides them; `-header-filter` is forwarded; multiprocessing pool uses `run_analysis()` per compile entry.
- Dependencies/integration: consumes `compile_commands.json`; shells out to `clang-tidy` with `-p <db>` and uses each entry’s `directory` as cwd.
- Risks: script references `os` inside `BrokenPipeError` handling but never imports it, so that path is broken; `type == "clang-analyzer"` still invokes `clang-tidy` with analyzer checks rather than a distinct analyzer binary; output ordering is nondeterministic under parallelism.
- Study notes: skips non-`.c`/`.cpp` inputs explicitly, which matters because kernel compile databases may include assembly.
