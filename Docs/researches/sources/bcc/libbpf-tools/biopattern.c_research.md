# Research: sources/bcc/libbpf-tools/biopattern.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/biopattern.c`
- Purpose/role: loads the per-device pattern counter program, applies optional disk filtering, and prints periodic `%RND/%SEQ/COUNT/KBYTES` summaries.
- Key points: it depends on `ensure_core_btf`, `partitions__load`, and `trace_helpers` partition lookups; `print_map` walks and deletes BPF counters after each report. Risks/study notes: summaries are interval-local because maps are cleared, and disk-name validation is entirely driven by the visible partition table snapshot.
