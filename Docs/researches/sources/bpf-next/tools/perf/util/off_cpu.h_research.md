# Research: sources/bpf-next/tools/perf/util/off_cpu.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/off_cpu.h`
- Purpose: declares off-CPU recording integration points and constants.
- Important symbols: `OFFCPU_EVENT`, `OFFCPU_SAMPLE_TYPES`, `OFFCPU_THRESH`, `off_cpu_prepare`, `off_cpu_write`.
- Dependencies/integration: feature-gated on `HAVE_BPF_SKEL`; intended for record/session code to add a BPF-backed off-CPU event stream.
- Risks/study notes: stub implementations return `-1` when BPF skeleton support is absent, so callers must handle unavailable functionality.
