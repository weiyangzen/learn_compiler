# Research: sources/bpf-next/tools/lib/bpf/libbpf_version.h

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf_version.h`
- Purpose: compile-time version constants for libbpf.
- Important symbols/configuration: `LIBBPF_MAJOR_VERSION 1`, `LIBBPF_MINOR_VERSION 8`.
- Dependencies: none beyond preprocessor inclusion.
- Integration role: feeds public version APIs/macros and gates deprecation logic in `libbpf_common.h`.
- Risks: changing these values affects deprecation macro expansion and version-reporting behavior across the library.
- Study notes: current headers are aligned to libbpf 1.8 in this subset.
