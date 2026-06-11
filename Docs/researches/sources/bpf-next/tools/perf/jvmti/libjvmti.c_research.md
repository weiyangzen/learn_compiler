# Research: sources/bpf-next/tools/perf/jvmti/libjvmti.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/jvmti/libjvmti.c`
Purpose: actual JVMTI agent entry implementation that subscribes to JVM code-generation events and forwards them to jitdump output.

Important symbols/configuration:
- Global `jvmti_agent` is the opaque writer handle from `jvmti_open()`.
- `compiled_method_load_cb()` handles JIT-compiled methods: extracts optional line mappings/source file names, builds symbol name from class+method+signature, writes debug info then code.
- `code_generated_cb()` handles dynamically generated code without method metadata.
- `Agent_OnLoad()` initializes the writer, acquires JVMTI env, requests capabilities, installs callbacks, and enables events.
- `Agent_OnUnload()` closes the writer.
- Optional line-table extraction is guarded by `HAVE_JVMTI_CMLR` and JVM location format support.

Dependencies:
- JVMTI APIs, optional `jvmticmlr.h`, and `jvmti_agent.h`.
- Uses `warnx`/`errx` for error reporting.

Integration role:
- Buildable as a JVM agent library that emits perf jitdump records so perf can symbolize JITed Java code.

Risks:
- Many allocations and JVMTI deallocations in callback paths; failure handling is partial and callback-time overhead may be nontrivial.
- Symbol name concatenation uses a VLA sized from JVMTI strings.
- Global agent handle and callback-driven writes assume process-global single-agent behavior.

Study notes:
- `get_line_numbers()` only records leaf inlined method frames (`methods[0]`); caller inline stack is explicitly ignored here.
