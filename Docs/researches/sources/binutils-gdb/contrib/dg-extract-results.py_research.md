# Research: sources/binutils-gdb/contrib/dg-extract-results.py

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/contrib/dg-extract-results.py`
- Purpose: merge DejaGnu `.sum` or `.log` outputs from parallelized test runs into a normalized combined report.
- Important symbols/configuration: model classes `ToolRun`, `VariationRun`, `HarnessRun`, `Segment`; controller `Prog`; globals `strict` and `sort_logs`; regexes for test-run headers, tool markers, result lines, and completion lines. `count_names` defines the recognized summary counters.
- Dependencies: only Python stdlib (`getopt`, `re`, `io`, `datetime`, `operator`); uses `safe_open` with `surrogateescape` to tolerate binary junk in logs.
- Integration role: reconstructs logical DejaGnu structure as tool -> variation -> harness -> segment/result, preserves or reorders chunks for `.log` mode, recomputes summary counts, and handles special `acats` formatting separately.
- Risks: parser is line-format-sensitive; unknown summary lines are fatal; ordering depends on heuristics like “first result key” and the gfortran-specific `gfortran.dg/g77/` hack; timeout warnings are rewritten into synthetic result lines.
- Study notes: this is a structured reimplementation of the shell script below. The distinction between segment replay for logs and sorted result replay for sums is the key architectural idea.
