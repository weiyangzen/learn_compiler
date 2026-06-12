# Research: sources/gcc/gcc/dbgcnt.cc

## Purpose
`dbgcnt.cc` implements GCC's debug-counter runtime, which lets developers gate specific optimizations or transformations after configurable invocation counts. It is a diagnostic and bug-isolation tool rather than a correctness feature.

## Important APIs/data structures
- `dbg_cnt(enum debug_counter)`: increments a named counter and returns whether the current event is enabled under the configured intervals.
- `dbg_cnt_counter`: exposes the raw count for a counter.
- `dbg_cnt_process_opt`: parses `-fdbg-cnt=` option syntax into per-counter intervals.
- `dbg_cnt_list_all_counters`: dumps configured counts and original intervals.
- `string2counter_map map[]`: generated name-to-enum table from `dbgcnt.def`.
- `limits[]` and `original_limits[]`: vectors of closed intervals (`std::pair<unsigned,unsigned>`) per counter.
- `count[]`: live invocation counts for each counter.

## Control flow
Initialization is mostly static: `dbgcnt.def` is expanded into both the enum-to-string map and the public enum definition in `dbgcnt.h`. At runtime, `dbg_cnt_process_opt` tokenizes the `-fdbg-cnt=` option by commas, then by colons, then by dashes to build one or more ranges per counter. Each validated interval is inserted by `dbg_cnt_set_limit_by_index`, sorted in descending lower-bound order, overlap-checked, and copied into `original_limits` for reporting.

When a guarded site calls `dbg_cnt`, the function increments the associated `count` and compares it with the active interval at the end of the vector. It returns:
- `true` when no limits were configured,
- `false` when the counter's interval list is empty,
- `true` inside the current closed interval,
- and pops intervals once their upper bound is reached.

Boundary hits emit a formatted marker to `stderr` and `dump_file` through `print_limit_reach`.

## Dependencies
- Uses `dbgcnt.def` and `dbgcnt.h` for counter definitions.
- Includes GCC diagnostics and dumping support via `diagnostic-core.h`, `dumpfile.h`, `intl.h`.
- Uses `vec<>`, `auto_vec`, `xstrdup`, `error`, and the selftest framework.

## Integration points
- Optimization passes like `dce.cc` and `dep-fusion.cc` call `dbg_cnt(...)` in gates or deletion loops to selectively suppress transformations.
- Command-line option handling routes `-fdbg-cnt=` strings into `dbg_cnt_process_opt`.
- Dump consumers can correlate `***dbgcnt: ...***` markers with pass logs to pinpoint the exact transformation count at failure.

## Risks
- This infrastructure can intentionally induce miscompilations if a counter cuts off only part of a logically coupled transformation sequence; `dce.cc` documents one such risk explicitly.
- Parsing uses `strtok`, so the input buffer is destructively modified and the function is not reentrant.
- Interval semantics depend on sort order and non-overlap invariants; mistakes here would yield confusing gating behavior.

## Test/build signals
- Under `CHECKING_P`, `dbgcnt_cc_tests()` asserts that `dbgcnt.def` remains alphabetically sorted by counter name.
- Error paths report malformed options, invalid names, reversed intervals, and interval overlap.
- There are no standalone unit tests beyond the selftest ordering check.
