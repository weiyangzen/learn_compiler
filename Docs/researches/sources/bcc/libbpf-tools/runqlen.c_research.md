# Research: sources/bcc/libbpf-tools/runqlen.c

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqlen.c`
Purpose: CLI/front-end for `runqlen`; sets up periodic perf-event sampling, reads mmap’d BSS histograms, and renders either queue-length histograms or queue-occupancy percentages.

Important symbols/configuration:
- `struct env` controls per-CPU output, occupancy mode, timestamps, host mode, sample frequency, verbosity.
- `open_and_attach_perf_event()` opens one `PERF_COUNT_SW_CPU_CLOCK` event per CPU and attaches `do_sample`.
- `ensure_core_btf()`/`cleanup_core_btf()` prepare CO-RE BTF for the object.
- `print_runq_occupancy()` collapses histogram slot 0 as idle and slots 1..N as queued.
- `print_linear_hists()` prints and clears one histogram per interval.

Dependencies:
- `runqlen.skel.h` generated skeleton.
- `btf_helpers.h` for CO-RE BTF setup.
- `trace_helpers.h` for `print_linear_hist()` and timestamps.
- libbpf plus `perf_event_open` syscall.

Integration role:
- Bridges kernel sampling to userspace presentation; unlike `runqlat`, it relies on mmap’d `.bss` instead of explicit map iteration.

Risks:
- Requires kernel support for mmap’ing BPF global data; code explicitly rejects older kernels when `obj->bss` is unavailable.
- Frequency configuration uses `perf_event_attr` with `.freq = 1` and `.sample_period = freq`; this relies on the kernel union field layout for sample frequency semantics.
- Offline CPUs are skipped silently except for non-`ENODEV` errors.
- The `max` macro is GNU-extension style and type-checks with address comparison.

Study notes:
- This tool samples state periodically, so it is statistical rather than event-exact.
- The userspace reset path is simple: copy `bss->hists[i]`, then assign `zero`.
