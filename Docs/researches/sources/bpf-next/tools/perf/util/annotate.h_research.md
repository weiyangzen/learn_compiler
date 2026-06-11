# Research: sources/bpf-next/tools/perf/util/annotate.h

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate.h`
- Purpose/integration: Shared annotation API/types header covering user options, disassembly line representation, per-symbol histograms, branch/IPC data, output callbacks, operand-location structs, and typed/basic-block helper entry points.
- Important symbols/deps: `struct annotation_options`, `struct disasm_line`, `struct annotation_line`, `struct annotated_source`, `struct annotated_branch`, `struct annotated_op_loc`, `struct annotated_basic_block`, plus inline helpers such as `disasm_line__has_local_offset()`, `annotation__histogram()`, and `annotation__pcnt_width()`.
- Risks/study notes: this header shows how many subsystems couple through annotation state: disassembly, UI formatting, branch stats, data typing, and locking; several behaviors are option-controlled globals via `annotate_opts` and `symbol_conf`, so caller ordering matters.
