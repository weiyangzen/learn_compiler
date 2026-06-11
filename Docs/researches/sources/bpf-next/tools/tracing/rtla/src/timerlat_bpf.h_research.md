# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_bpf.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_bpf.h`
- Purpose: shared BPF-facing constants and conditional userspace API surface for timerlat BPF support.
- Important symbols/config: `enum summary_field`; real declarations under `HAVE_BPF_SKEL`; stub inline fallbacks returning failure when BPF skeleton support is absent.
- Dependencies/integration: included by both BPF C code (`__bpf__` path) and normal userspace timerlat code.
- Risks/study notes: the stubbed interface makes feature probing easy (`have_libbpf_support()`), but callers must handle the “compiled without BPF” path explicitly.
