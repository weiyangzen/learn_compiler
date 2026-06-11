# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_bpf.c

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_bpf.c`
- Purpose: userspace libbpf wrapper for loading, configuring, attaching, querying, and destroying the timerlat BPF program, plus loading an optional BPF action program.
- Important symbols/config: global skeleton pointer `bpf`, optional action-program objects `obj/prog`, map readers `timerlat_bpf_get_hist_value()` / `timerlat_bpf_get_summary_value()`, ring-buffer wait `timerlat_bpf_wait()`.
- Dependencies/integration: compiled only with `HAVE_BPF_SKEL`; depends on generated `timerlat.skel.h` and libbpf APIs, and is called from timerlat mode/config/runtime code.
- Risks/study notes: `timerlat_bpf_wait()` recreates the ring buffer each call; summary/hist readers expect caller-provided buffers sized for `nr_cpus`; action-program loading hardcodes the function name `action_handler`.
