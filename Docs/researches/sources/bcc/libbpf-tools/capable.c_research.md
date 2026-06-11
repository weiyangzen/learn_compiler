# Research: sources/bcc/libbpf-tools/capable.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/capable.c`
- Purpose/role: CLI and renderer for capability checks, including optional extra fields and symbolized stack traces.
- Key points: it maps `-u pid|cgroup` to `enum uniqueness`, sizes the stack-trace map before load, creates `ksyms`/`syms_cache`, polls perf events, and prints stacks by walking the BPF `info` and `stackmap` maps. Risks/study notes: `print_map()` walks the whole `info` map for every event and never deletes entries, so stack output can repeat/grow unbounded; stack-depth/storage tuning materially affects memory use and output fidelity.
