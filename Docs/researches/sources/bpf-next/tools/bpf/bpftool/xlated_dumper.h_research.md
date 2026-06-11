# Research: sources/bpf-next/tools/bpf/bpftool/xlated_dumper.h

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/xlated_dumper.h`
- Purpose: shared dump-time data model and function declarations for instruction dumping.
- Important symbols: `struct kernel_sym`, `struct dump_data`, and prototypes for symbol loading/search and dump modes.
- Dependencies/integration: included by `prog.c` and `xlated_dumper.c`; carries BTF, func-info, line-info, JIT symbol arrays, and a scratch buffer for formatting.
- Risks/study notes: effectively part of bpftool’s internal dumping ABI. `scratch_buff` sizing and pointer fields reflect assumptions used by disassembly callbacks.
