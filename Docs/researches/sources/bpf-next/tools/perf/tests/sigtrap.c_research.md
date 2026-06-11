# Research: sources/bpf-next/tools/perf/tests/sigtrap.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/sigtrap.c`
C unit test for synchronous `SIGTRAP` delivery from breakpoint perf events. Core pieces are `make_event_attr()` configuring a `PERF_TYPE_BREAKPOINT` with `.sigtrap=1`, optional BTF-based feature detection (`attr_has_sigtrap`, `kernel_with_sleepable_spinlocks`), the `sigtrap_handler`, worker threads that repeatedly touch `ctx.iterate_on`, and `run_stress_test` validating signal counts and `siginfo`. Dependencies are perf-event open, hardware breakpoint support, pthreads, and optionally BTF/vmlinux access. Integration role is low-level API/ABI validation for `sigtrap` perf_event_attr behavior. Risks/study notes: RT kernels with sleepable spinlocks can under-deliver traps and are explicitly treated as skip.
