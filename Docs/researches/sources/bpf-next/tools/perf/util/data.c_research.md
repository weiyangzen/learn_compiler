# Research: sources/bpf-next/tools/perf/util/data.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/data.c`
- Purpose: low-level open/read/write/seek/switch helpers for `perf.data`, including directory-formatted perf data sets and pipe/stdin-stdout handling.
- Important symbols/config:
  - `perf_data__open()` decides between pipe, single file, and directory layouts.
  - `perf_data__create_dir()` / `perf_data__open_dir()` manage `data.N` shard files for directory format.
  - `check_pipe()`, `check_backup()`, `is_dir()` shape open-time behavior.
  - `perf_data__switch()` renames the current file and reopens a new one for rotation/switch-output scenarios.
  - `perf_data__make_kcore_dir()`, `perf_data__kallsyms_name()`, `perf_data__guest_kallsyms_name()` support kernel-symbol sidecar directories.
- Dependencies:
  - Standard POSIX file APIs, `rm_rf_perf_data()`, rlimit helper, perf header magic utilities.
- Integration role: foundational I/O wrapper used by perf session readers/writers and by higher-level utilities like auxtrace loaders.
- Risks:
  - Directory scanning/opening is filename-convention-based (`data.` prefix) and assumes a valid `DIR_FORMAT` feature/version elsewhere.
  - `has_kcore_dir()` compares with `strncmp()` and appears to set `result` directly from the return value, which reads like a likely logic bug.
  - Backup-on-write renames existing output to `.old`; failure handling is user-visible and can surprise automation.
- Study notes:
  - Directory mode is split between the header file `data` and per-CPU/per-thread shard files `data.N`.
  - `use_stdio` is effectively pipe-only; regular files use raw fds.
