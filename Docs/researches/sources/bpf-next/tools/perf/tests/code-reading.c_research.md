# Research: sources/bpf-next/tools/perf/tests/code-reading.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/code-reading.c`
- Purpose: validates that perf’s object-code reader (`dso__data_read_offset`) returns the same bytes as `objdump` for sampled IP regions in user and kernel code.
- Important symbols/config: `tested_section` RB-tree deduplication, objdump parsers (`read_objdump_chunk/line/output`), `read_object_code()`, and `do_test_code_reading()` which records real samples from synthetic filesystem/sort/syscall activity.
- Dependencies/integration: depends on `machine`, `thread`, `map`, `dso`, `evlist`, live perf recording, external `objdump`, and optional kernel-module decompression.
- Risks/study notes: many platform-specific heuristics are embedded, including RISC-V objdump workarounds and special handling for kcore/kallsyms inaccuracies; useful as a high-value reference for cross-checking perf’s symbol/map/data stack.
