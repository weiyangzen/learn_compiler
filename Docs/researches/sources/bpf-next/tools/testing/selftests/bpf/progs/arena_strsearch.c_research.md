# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/arena_strsearch.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/arena_strsearch.c`
- Purpose: self-contained arena-backed glob-matching test suite executed inside BPF.
- Important symbols/config: stores all test vectors in a single `__arena` string blob `glob_tests`; `test()` wraps `glob_match`; `arena_strsearch()` walks the encoded test list, counts successes, and returns `-1` if any case failed.
- Dependencies/integration: depends on `bpf_experimental.h` and the included `bpf_arena_strsearch.h` implementation, plus helper `bpf_arena_strlen()`.
- Risks/study notes: notable design choice is packing pattern/string pairs into one arena string to force section placement; the loop uses `cond_break`/bounded-loop infrastructure rather than dynamic parsing with arbitrary lengths.
