# Research: sources/bpf-next/include/trace/stages/stage3_trace_output.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage3_trace_output.h`
- Purpose: stage 3 defines printing-time accessors and symbolic/flag rendering helpers for trace output code generation.
- Important symbols/config: `__get_dynamic_array`, `__get_str`, relative-field getters, `__print_flags`, `__print_symbolic`, hex/array printers, and IRQ-context macros are all defined here; `TP_printk` appends a newline.
- Dependencies/integration: consumed by generated raw output functions and by stage 6 for some reused helpers.
- Risks/study notes: these macros target trace-seq builders (`p`, `iter`), not runtime event production; they define the textual ABI seen in `trace_pipe` and format files.
