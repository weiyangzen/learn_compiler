# Research: sources/bpf-next/tools/perf/util/dump-insn.h

Source group: `group-004550-754b3e0f2853`
Grouped report: `Docs/researches/groups/group-004550-754b3e0f2853_research.md`

## `sources/bpf-next/tools/perf/util/dump-insn.h`
- Purpose: small interface for raw instruction dumping and unconditional-branch classification.
- Key pieces: `MAXINSN` is fixed at 15, and `struct perf_insn` carries the thread/machine/cpumode/bitness/CPU context plus a 256-byte output buffer.
- Dependencies/integration: intended for arch-specific decoding helpers elsewhere in perf.
- Risks/study notes: the fixed max instruction length matches x86 assumptions and may not generalize to all architectures without external guarding; this header is ABI-light and deliberately minimal.
