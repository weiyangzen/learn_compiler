# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_strsearch.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_arena_strsearch.h`
- Purpose: arena-aware string helpers: a simple `strlen` and a non-recursive shell-style `glob_match`.
- Important symbols: `bpf_arena_strlen()`, `glob_match()`, backtracking state `back_pat` / `back_str`, character-class parsing, and `cond_break` hooks for verifier-friendly looping.
- Dependencies/integration: depends on `bpf_arena_common.h` for address-space annotations and `cond_break`.
- Risks/study notes: matching is intentionally quadratic in the worst case and does not special-case `/` or leading `.`. The implementation treats unmatched `[` as a literal, matching the comment.
