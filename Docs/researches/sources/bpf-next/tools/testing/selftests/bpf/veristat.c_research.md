# Research: sources/bpf-next/tools/testing/selftests/bpf/veristat.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/veristat.c`
Purpose: a full verifier-statistics CLI that loads BPF objects or replays CSVs, collects verifier logs/stats, filters/sorts/compares results, dumps xlated/jited programs, and optionally measures per-load memory peak via a transient cgroup v2. Important symbols/configuration include the global `env`, stat enums/spec parsers, CSV replay/comparison mode, filter grammar, global-variable preset machinery using BTF/datasec maps, object fixups for struct_ops/freplace, verifier-log parsing, and cgroup-based `MEMORY_PEAK`. Integration role: this is a tooling layer around libbpf and selftest BPF objects, not a kernel test itself; it turns verifier behavior into structured datasets. Risks/study notes: the file mixes CLI parsing, ELF/BTF inspection, BPF loading, and reporting in one unit, so error handling and ownership are broad; comparison mode also assumes identical CSV column layouts.
