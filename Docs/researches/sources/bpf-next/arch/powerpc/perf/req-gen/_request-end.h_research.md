# Research: sources/bpf-next/arch/powerpc/perf/req-gen/_request-end.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/req-gen/_request-end.h`
Purpose: cleanup counterpart to `_request-begin.h` for per-request macro definitions.
Key symbols/config: undefines `REQUEST`, `__field`, `__array`, `__count`, and request metadata macros.
Dependencies/integration: closes each generated request-definition scope.
Risks/study notes: protects later request blocks from leaking previous request identity.
