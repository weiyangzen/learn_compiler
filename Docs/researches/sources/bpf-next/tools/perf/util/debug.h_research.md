# Research: sources/bpf-next/tools/perf/util/debug.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/debug.h`
- Purpose: debug/logging macros and function declarations used throughout perf util code.
- Important symbols/config:
  - Macros `pr_err`, `pr_warning`, `pr_info`, `pr_debug`, `pr_debugN`, `pr_time_N`, `ui__warning_once`, and `pr_debug2_peo`.
  - Declares the global debug variables exported by `debug.c`.
  - Declares stack-dump, debug-option, and print helper APIs.
- Dependencies: stdio/stdarg, Linux compiler helpers, `u64` formatting via included headers.
- Integration role: thin façade over `eprintf*()` to standardize logging style and verbosity handling.
- Risks:
  - Many macros expand to expressions/statements with side effects; callers need typical macro hygiene.
- Study notes:
  - `pr_fmt` override support lets each file namespace its log messages without changing the backend.
