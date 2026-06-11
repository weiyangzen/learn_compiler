# Research: sources/bcc/src/python/bcc/utils.py

Source group: `group-000076-565d518230b0`
Grouped report: `Docs/researches/groups/group-000076-565d518230b0_research.md`

## `sources/bcc/src/python/bcc/utils.py`
- Purpose: shared low-level utilities for CPU enumeration, byte coercion, process-language detection, byte printing, and `STRCMP` source rewriting.
- Important symbols/configuration: `_read_cpu_range()`, `get_online_cpus()`, `get_possible_cpus()`, `detect_language()`, `ArgString`, `_assert_is_bytes()`, `StrcmpRewrite`.
- Dependencies: `libbcc` for language detection; standard `warnings`, `traceback`, `re`.
- Integration role: heavily reused by the higher-level BCC API for consistent bytes handling and environment introspection; `StrcmpRewrite` generates inline BPF helper functions used by tools that compile filter expressions.
- Risks: `_assert_is_bytes()` globally depends on `_strict_bytes` and otherwise silently coerces with only a deprecation warning; CPU parsing trusts sysfs formatting; `detect_language()` does not free the returned libbcc pointer in visible code.
- Study notes: `ArgString` preserves filesystem encoding boundaries cleanly; `StrcmpRewrite` chooses `bpf_probe_read_user` when a probe is user-space or explicitly tagged, and returns updated expression text plus accumulated helper-function source.
