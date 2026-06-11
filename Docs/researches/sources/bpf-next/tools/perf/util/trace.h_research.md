# Research: sources/bpf-next/tools/perf/util/trace.h

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace.h`
Tiny feature-gated interface for BPF-backed trace summary support. With `HAVE_BPF_SKEL`, it exposes lifecycle and printing functions; otherwise it compiles to stubs. Integration role is to let higher-level trace code call summary hooks without ifdefs. Risk is semantic drift between stub and real implementations if callers forget to check return values.
