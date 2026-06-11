# Research: sources/bpf-next/tools/perf/tests/vmlinux-kallsyms.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/tests/vmlinux-kallsyms.c`
Purpose: compares symbols and module maps loaded from a matched `vmlinux` against `/proc/kallsyms` to detect mismatches in perf’s kernel symbol ingestion. Key pieces are `is_ignored_symbol`, the three map-comparison callbacks, and `test__vmlinux_matches_kallsyms`; dependencies span `machine`, `map`, `dso`, `symbol`, map iteration helpers, and generated relocation/unmap behavior via `map__unmap_ip`. Risk/study notes: this test is highly environment-sensitive, skips when kernel maps or matching `vmlinux` cannot be loaded, tolerates some end-address skew and many arch-specific symbol naming artifacts, and only promotes obvious missing-symbol cases to failure.
