# Research: sources/bpftrace/tests/config.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/config.cpp`
- Purpose: validates runtime `Config` key parsing and normalization outside the AST config block.
- Key symbols: `Config::set()` exercised for booleans, integers, strings, enums, case-insensitive/prefix-insensitive key lookup, and error reporting for unknown or env-only keys.
- Integration/risk/study notes: protects CLI/env/config plumbing behavior and default assumptions like `print_maps_on_exit == true`. Errors are string-matched, so diagnostic wording is part of the contract here.
