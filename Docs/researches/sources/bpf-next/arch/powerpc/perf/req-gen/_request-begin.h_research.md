# Research: sources/bpf-next/arch/powerpc/perf/req-gen/_request-begin.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/req-gen/_request-begin.h`
Purpose: per-request wrapper macros that inject current request metadata (`REQUEST_NAME`, `REQUEST_NUM`, `REQUEST_IDX_KIND`) into generic field/count/array handlers.
Key symbols/config: `REQUEST(r_contents)`, `__field`, `__array`, `__count`.
Dependencies/integration: expects the three `REQUEST_*` metadata macros to be predefined by the including request file.
Risks/study notes: this is the core adapter layer between declarative request descriptions and multi-pass code generation; it is fragile to naming/order mistakes.
