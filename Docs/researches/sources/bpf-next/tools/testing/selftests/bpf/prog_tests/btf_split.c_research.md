# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_split.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_split.c`
Purpose: tests creation, dumping, raw serialization, and reparsing of split and multi-split BTF hierarchies.

Important symbols/configuration: `__test_btf_split(bool multi)` builds a base BTF (`btf1`), a first split (`btf2`), and optionally a second split (`btf3` on top of `btf2`). It checks inherited pointer size, cross-split visibility rules, C dumping output, raw file writing via `btf_raw_write()`, and reparsing with `btf__parse_split()`.

Dependencies/integration: uses libbpf split-BTF APIs plus memstream dumping. Temp files are part of the round-trip validation.

Risks: exact raw `memcmp` between original and reparsed types assumes stable serialization. Multi-split coverage is narrow but sensitive to split-chain semantics.

Study notes: this is the best visible example here of how split BTF layers compose and how type IDs remain globally visible through the chain.
