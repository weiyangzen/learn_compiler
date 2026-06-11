# Research: sources/bpf-next/tools/perf/check-header_ignore_hunks/lib/list_sort.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/check-header_ignore_hunks/lib/list_sort.c`
Purpose: ignore-spec chunk for `check-headers.sh`; this is not a full source file, but a patch hunk pattern describing acceptable divergence from upstream `lib/list_sort.c`.

Important symbols/configuration:
- The chunk adds `u8 count` and a periodic `cmp(priv, b, b)` callback during long tail merges.
- Comment explains intent: allow clients’ `cmp()` to trigger `cond_resched()` periodically even when merge remainder requires no comparisons.

Dependencies:
- Consumed by `check-headers.sh` via `grep -vf` against `diff -u` output.

Integration role:
- Encodes an allowed local perf-side deviation from the kernel copy when ABI/header sync is checked.

Risks:
- Because this is pattern-based diff filtering, mismatched hunk text or upstream churn can cause false failures or accidental masking of nearby changes.

Study notes:
- Treat as maintenance metadata, not executable code in this subset.
