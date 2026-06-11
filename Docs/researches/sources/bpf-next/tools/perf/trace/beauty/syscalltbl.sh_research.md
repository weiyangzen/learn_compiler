# Research: sources/bpf-next/tools/perf/trace/beauty/syscalltbl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/syscalltbl.sh`
Large build script that generates per-architecture syscall-number-to-name tables and name-sorted index tables into a C header, then assembles a `struct syscalltbl syscalltbls[]` keyed by ELF `e_machine`. Important behavior includes ABI filtering per input table, 32/64-bit conditional selection, and special zero-padding before sort so names with numeric suffixes match runtime `strcmp` order; risk is complexity and heavy dependence on the exact layout of many `syscall.tbl` sources.
