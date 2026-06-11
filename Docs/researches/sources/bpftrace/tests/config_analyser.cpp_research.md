# Research: sources/bpftrace/tests/config_analyser.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/config_analyser.cpp`
- Purpose: tests the AST config pass that parses `config = { ... }` blocks and writes into `BPFtrace::config_`.
- Key symbols: pass pipeline is parse + `CreateConfigPass()`; helpers validate diagnostics, warnings, and side effects on live config fields like `max_map_keys`, `stack_mode`, `user_symbol_cache_type`, and `log_size`.
- Integration/risk/study notes: bridges source-level config statements to runtime config mutation. Important risk areas are env-only keys, type mismatches, deprecated settings, and exact diagnostic spans.
