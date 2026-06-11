# Research: sources/bpf-next/include/trace/stages/stage7_class_define.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/trace/stages/stage7_class_define.h`
- Purpose: final stage for producing human-readable print format strings for userspace.
- Important symbols/config: swaps `__entry` to `REC`, hardcodes IRQ flag masks, and turns `TP_printk` into a literal stringized print format.
- Dependencies/integration: feeds the `print_fmt` stored in trace event descriptors and exposed to tools.
- Risks/study notes: comments explicitly say this code is not executed in-kernel; it defines parser-facing metadata, not runtime behavior.
