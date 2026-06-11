# Research: sources/bpf-next/tools/lib/bpf/libbpf.map

Source group: `group-004427-1fb88b2982ce`
Grouped report: `Docs/researches/groups/group-004427-1fb88b2982ce_research.md`

## `sources/bpf-next/tools/lib/bpf/libbpf.map`
- Purpose: ELF symbol version script controlling which libbpf symbols are exported and in which ABI version they first appeared.
- Important symbols/configuration: version nodes from `LIBBPF_0.0.1` through `LIBBPF_1.8.0`; `global:` lists exported APIs; `local: *;` hides everything else.
- Dependencies: tied directly to the public declarations in `libbpf.h`/`libbpf_legacy.h` and to symbol-versioning support in internal build logic.
- Integration role: this is the ABI contract for shared-library consumers. It preserves old symbol versions while allowing new APIs to be added incrementally.
- Risks: header declarations and version script must stay aligned. Missing exports, wrong version placement, or accidental exposure of internal symbols would break consumers or compatibility promises.
- Study notes: useful for dating APIs. For example, `bpf_program__clone` appears in `LIBBPF_1.8.0`, `bpf_object__prepare` in `LIBBPF_1.6.0`, and many legacy getters remain exported for compatibility.
