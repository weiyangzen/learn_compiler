# Research: sources/bpf-next/scripts/atomic/gen-atomic-instrumented.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/gen-atomic-instrumented.sh`
- Purpose: generates `include/linux/atomic/atomic-instrumented.h`, the public atomic wrappers that add KASAN/KCSAN/instrumentation hooks around raw operations.
- Important symbols: `gen_param_check()` and `gen_params_checks()` select `instrument_atomic_read`, `instrument_atomic_write`, `instrument_atomic_read_write`, `instrument_read_write`, and memory-barrier hooks; `gen_xchg()` emits macro wrappers for exchange/cmpxchg families.
- Dependencies/integration: sources `atomic-tbl.sh`; generated header includes `linux/instrumented.h` and calls `raw_atomic*` functions/macros.
- Risks/study notes: comment typos aside, the distinction between instrumented and raw APIs is the key design point. Release/full-order variants inject `kcsan_release()` or `kcsan_mb()` before the raw operation, so generated semantics are partly in this script, not only in arch code.
