# Research: sources/bpftrace/src/bpfmap.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/bpfmap.h`
- Purpose: declares `BpfMap`, map-related error type, internal map enums, and name translation helpers.
- Important symbols: `BpfMapError`, `BpfMap`, `MapType`, `bpf_map_name()`, `bpftrace_map_name()`.
- Dependencies: libbpf, `MapInfo`, `OpaqueValue`, `SizedType`.
- Integration role: unified map abstraction for runtime operations and pretty-printing.
- Risks: `AT_` prefix translation is a naming contract between bpftrace syntax and libbpf-legal map names.
