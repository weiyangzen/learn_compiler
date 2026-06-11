# Research: sources/binutils-gdb/gprofng/examples/mxv-pthreads/experiments/profile.sh

Source group: `group-000458-969f23c9a025`
Grouped report: `Docs/researches/groups/group-000458-969f23c9a025_research.md`

## `sources/binutils-gdb/gprofng/examples/mxv-pthreads/experiments/profile.sh`
Purpose: demonstration script that runs a `gprofng` collection session against the pthreads matrix-vector example, then prints several textual reports.

Important symbols/configuration:
- Workload params: `rows=4000`, `columns=2000`, `threads=2`.
- Experiment output dir: `exp_directory=experiment.$threads.thr.er`.
- Main collection command: `gprofng collect app -O $exp_directory $exe -m $rows -n $columns -t $threads`.
- Report commands show function overview, top-5 functions, source for `mxv_core`, and disassembly for `mxv_core`.

Dependencies:
- Requires `gprofng` in `PATH`.
- Requires executable `../experiments/mxv-pthreads` to exist and be executable.
- Script syntax uses C-shell style conditionals (`if (test ...) then`), so it depends on the invoking shell matching that style rather than POSIX `sh`.

Integration role:
- User-facing tutorial glue for the example program.
- Exercises the profiling CLI against a known workload and highlights symbol-level/source-level report paths.

Risks:
- No shebang; execution semantics depend on caller shell.
- Shell syntax is not Bourne-compatible despite looking like a shell script, so running it under `/bin/sh` or `bash` directly may fail.
- Overwrites/reuses a fixed experiment directory name for the chosen thread count.

Study notes:
- Useful for seeing the intended `gprofng` UX: collect first, then `display text` with different views.
- `mxv_core` is the chosen hotspot symbol, so the example code is shaped to make that function profile cleanly.
