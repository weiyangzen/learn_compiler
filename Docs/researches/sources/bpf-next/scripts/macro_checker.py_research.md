# Research: sources/bpf-next/scripts/macro_checker.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/macro_checker.py`
Purpose: static checker for function-like macros with unused parameters. Key symbols/functions: CLI arg parsing, `macro_pattern`, `check_macro()`, `macro_strip()`, `file_check_macro()`, `dir_check_macro()`, `correct_macros` cache. Dependencies: Python `re`/`os`/`argparse`, source files ending in `.c` or `.h`, optional `--verbose` for conditional-compilation scanning. Integration role: standalone linting script that heuristically reduces false positives by ignoring known patterns and conditional contexts. Risks/study notes: parser is regex-based and intentionally heuristic; macro continuation handling is simplistic, global `correct_macros` can suppress later reports by name, and the script prints rather than returns structured results.
