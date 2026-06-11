# Research: sources/bpf-next/tools/testing/selftests/futex/functional/futex_priv_hash.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/futex/functional/futex_priv_hash.c`
Purpose: tests `prctl(PR_FUTEX_HASH, ...)` for per-process private futex hash sizing, auto-init, auto-growth, manual override, and fallback to global hash.

Important symbols/configuration: local fallback defines for `PR_FUTEX_HASH_*`; helper setters/getters; thread swarm with PI mutex contention to provoke futex usage; `futex_dummy_op()` forces delayed auto-resize progress by creating timed futex contention.

Dependencies: `prctl`, pthreads, kselftest harness.

Integration role: covers a newer process-level futex tuning ABI.

Risks: auto-resize timing is heuristic and retried up to 20 times; behavior depends on CPU count (>16 needed for auto-growth check). Global hash switch is irreversible in the process, so test order matters.

Study notes: the file documents important semantics: bucket hash is lazily initialized on first thread/futex use, manual setting disables future auto-resize, and setting slots to `0` requests shared/global hash permanently.
