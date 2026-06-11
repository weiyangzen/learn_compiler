# Research: sources/bpf-next/kernel/kcov.c

Source group: `group-003917-7801e779d009`
Grouped report: `Docs/researches/groups/group-003917-7801e779d009_research.md`

## `sources/bpf-next/kernel/kcov.c`
- Purpose: KCOV runtime for compiler-instrumented coverage collection, including per-task tracing, comparison operand tracing, and remote coverage collection for background threads and softirqs.
- Important symbols/configuration: `struct kcov`; remote bookkeeping `struct kcov_remote`, `kcov_remote_map`, `kcov_remote_areas`; instrumentation entrypoints `__sanitizer_cov_trace_pc()` and `__sanitizer_cov_trace_cmp*()`; lifecycle helpers `kcov_start()`/`kcov_stop()`/`kcov_disable()`; user API via `kcov_ioctl()` handling `KCOV_INIT_TRACE`, `KCOV_ENABLE`, `KCOV_DISABLE`, `KCOV_REMOTE_ENABLE`; remote APIs `kcov_remote_start()`, `kcov_remote_stop()`, `kcov_common_handle()`. `CONFIG_KCOV_ENABLE_COMPARISONS`, `CONFIG_KCOV_SELFTEST`, and `CONFIG_RANDOMIZE_BASE` matter.
- Dependencies: debugfs file interface, vmalloc-backed shared buffers, per-CPU local locks, task fields (`kcov_*`), KMSAN unpoisoning, sanitizer/compiler instrumentation ABI, softirq/task context detection.
- Integration role: backend used by fuzzers and kernel testing tools to collect execution traces from syscalls and selected async work.
- Risks: correctness relies on careful ordering between mode publication and buffer writes. Remote coverage has complex lifetime rules involving `sequence`, per-CPU saved state, and global handle maps. The code explicitly avoids tracing most interrupt contexts; misuse of remote annotations can produce lost coverage or state corruption.
- Study notes: there are effectively two data planes: direct per-task coverage into the mmap’d user buffer, and remote collection into temporary areas later merged by `kcov_move_area()`. The first word of the buffer is a count, not coverage data.
