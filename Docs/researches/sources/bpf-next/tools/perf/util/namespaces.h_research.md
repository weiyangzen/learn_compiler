# Research: sources/bpf-next/tools/perf/util/namespaces.h

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/namespaces.h`
- Purpose: public namespace and `nsinfo` declarations.
- Important symbols: `struct namespaces`, RC-declared `struct nsinfo`, `struct nscookie`, `nsinfo__*` APIs, `perf_ns__name`, and `nsinfo__zput`.
- Dependencies/integration: depends on perf record namespace event layout and `internal/rc_check.h`.
- Risks/study notes: `nsinfo` is refcounted through the RC-check wrapper, so direct field access should go through provided accessors/macros.
