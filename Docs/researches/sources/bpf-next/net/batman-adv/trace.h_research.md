# Research: sources/bpf-next/net/batman-adv/trace.h

Source group: `group-004029-9464dcd0383e`
Grouped report: `Docs/researches/groups/group-004029-9464dcd0383e_research.md`

## `sources/bpf-next/net/batman-adv/trace.h`
- Purpose: tracepoint declarations for batman-adv debug logging.
- Important symbols: `TRACE_SYSTEM batadv`; `TRACE_EVENT(batadv_dbg, ...)` records device name, driver name, and formatted message; when `CONFIG_BATMAN_ADV_TRACING` is off, `TRACE_EVENT` is redefined to emit empty inline stubs.
- Dependencies/config: depends on Linux tracepoint macros and `main.h`; `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE` are set for generated trace code.
- Integration role: bridges batman-adv logging into kernel tracing without forcing tracing support at compile time.
- Risks/study notes: formatting payload is dynamic (`__vstring` from `va_format`), so trace output structure is stable but message contents are free-form.
