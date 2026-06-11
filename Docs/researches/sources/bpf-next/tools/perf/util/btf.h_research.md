# Research: sources/bpf-next/tools/perf/util/btf.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/btf.h`
- Purpose: declaration header for the local BTF helper.
- Important symbols/config: forward decls for `struct btf`, `struct btf_member`, and `__btf_type__find_member_by_name()`.
- Dependencies/integration: lightweight wrapper around libbpf-facing helper code.
- Risks: include guard name lacks `_H` suffix but is consistent internally.
- Study notes: intended for util-side code, not BPF side.
