# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_build_id_nmi.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stacktrace_build_id_nmi.c`
- Purpose: analogous to `stacktrace_build_id.c`, but forces collection from a perf-event/NMI context and relaxes validation accordingly.
- Important symbols: overrides `skel->progs.oncpu` type to `BPF_PROG_TYPE_PERF_EVENT`; uses `perf_event_open` on CPU cycles; intentionally skips `compare_stack_ips()` because NMI build-id translation has known limitations.
- Dependencies: same skeleton as the non-NMI test, perf infrastructure, `taskset` and `urandom_read`, and `read_perf_max_sample_freq()`.
- Integration role: confirms build-id collection works enough under NMI to populate consistent maps and include the target binary’s build ID.
- Risks/study notes: highly environment-dependent; skips when hardware cycles perf events are unavailable; verifier/load path differs because program type is overridden before load.
