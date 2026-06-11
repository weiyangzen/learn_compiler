# Research: sources/bpf-next/arch/powerpc/perf/req-gen/_begin.h

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/req-gen/_begin.h`
Purpose: bootstrap header for the request-generation macro system; defines include-time helpers and canonical begin/end generated-header names.
Key symbols/config: `CAT2_STR`, `I(...)`, `REQ_GEN_PREFIX`, `REQUEST_BEGIN`, `REQUEST_END`.
Dependencies/integration: meant to be included by request-definition headers that later include generated helpers from `req-gen/_request-begin.h` and `_request-end.h`.
Risks/study notes: macro namespace is intentionally global and later cleaned up by `_end.h`; ordering matters.
