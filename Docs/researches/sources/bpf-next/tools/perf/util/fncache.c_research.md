# Research: sources/bpf-next/tools/perf/util/fncache.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/fncache.c`
- Purpose: process-global cache for file readability checks to avoid repeated `access()` calls.
- Important symbols/config:
  - Global lazy singleton `fncache` initialized with `pthread_once`.
  - `lookup_fncache()`, `update_fncache()`, `file_available()`.
  - Hash/equality use string hash and `strcmp`.
- Dependencies: local `hashmap`, pthread one-time init, `access()`.
- Integration role: shared micro-optimization for code paths probing many candidate files.
- Risks:
  - Cache has no eviction and no invalidation; stale results persist for process lifetime.
  - Underlying hashmap is not thread-safe beyond one-time initialization; concurrent reads/writes after init are unprotected.
- Study notes:
  - Despite the comment, bounded usage must be ensured by callers; otherwise this is an unbounded global cache.
