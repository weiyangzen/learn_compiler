# Research: sources/bpf-next/tools/perf/jvmti/jvmti_agent.h

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/jvmti/jvmti_agent.h`
Purpose: public internal interface between the JVMTI callback layer and the jitdump writer.

Important symbols/configuration:
- `jvmti_line_info_t` carries PC, line, discriminator, and owning `jmethodID`.
- Declares `jvmti_open`, `jvmti_close`, `jvmti_write_code`, `jvmti_write_debug_info`.
- Wrapped in `extern "C"` for C++ consumers.

Dependencies:
- JVMTI headers and fixed-width integer types.

Integration role:
- Shared header for `jvmti_agent.c` and `libjvmti.c`.

Risks:
- Small and stable; mismatch with jitdump writer or JVMTI callback expectations would break Java profiling integration.

Study notes:
- `jmethodID` retention inside line entries is used later to recover source file names.
