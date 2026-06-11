# Research: sources/elfutils/src/stacktrace.c

Source group: `group-004720-4dd92a059c80`
Grouped report: `Docs/researches/groups/group-004720-4dd92a059c80_research.md`

## `sources/elfutils/src/stacktrace.c`
- Purpose: implements an experimental stack-sample processor that reads Sysprof capture streams, optionally unwinds raw user stack samples into callchain frames with `libdwfl`, and writes a transformed Sysprof stream.
- Important symbols/configuration: `processing_mode` supports `none`, `passthru`, and `naive`; diagnostics are controlled by `show_frames`, `show_samples`, `show_failures`, `show_summary`, plus `ELFUTILS_STACKTRACE_VERBOSE`; `SysprofReader` is a custom buffered frame reader; `dwfltab` caches per-process `Dwfl`/stats; `sysprof_unwind_cb()` is the main transformation hook.
- Dependencies: compile-time gated Sysprof headers (`sysprof-4` or `sysprof-6`); Linux perf register ABI headers; private `../libdwfl/libdwflP.h` and `dwfl_stacktrace` APIs for sample unwinding and process tracking; `ebl` for machine-specific register metadata.
- Integration role: `main()` opens input/output, sets SIGINT handling, initializes a `Dwflst_Process_Tracker`, writes the Sysprof file header through unchanged, then runs one of the callback pipelines over the remaining frames.
- Risks: `sysprof_reader_getheader()` and buffer fill logic rely on single `read()` calls and do not distinguish EOF from malformed/truncated frames cleanly; `pid_find_comm()` trims the buffer using `linelen` capacity rather than the `getline()` return length; in `sysprof_unwind_cb()`, the summary path dereferences `dwfl_ent` after `dwfltab_find()` without a null check; architecture support is hard-coded to x86/ARM family and selected at runtime from `uname()`.
- Study notes: non-`STACK_USER` frames are passed through byte-for-byte after reversing the earlier byte-swap; unwinding uses `dwflst_perf_sample_getframes()` plus `ebl_perf_frame_regs_mask()` and `sp_reg_index()` helpers; the final summary reports per-PID lost samples and least-preferred unwind source observed.
