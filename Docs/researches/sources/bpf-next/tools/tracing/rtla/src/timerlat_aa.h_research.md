# Research: sources/bpf-next/tools/tracing/rtla/src/timerlat_aa.h

Source group: `group-004678-c8cc3038d406`
Grouped report: `Docs/researches/groups/group-004678-c8cc3038d406_research.md`

## `sources/bpf-next/tools/tracing/rtla/src/timerlat_aa.h`
- Purpose: small public interface for timerlat auto-analysis lifecycle and execution.
- Important symbols/config: `timerlat_aa_init()`, `timerlat_aa_destroy()`, `timerlat_auto_analysis()`.
- Dependencies/integration: used by `timerlat.c`; relies on types declared elsewhere (`struct osnoise_tool`, `enum stack_format`).
- Risks/study notes: header is intentionally minimal; most semantics are encoded in the implementation and in the `timerlat_params` fields that control AA behavior.
