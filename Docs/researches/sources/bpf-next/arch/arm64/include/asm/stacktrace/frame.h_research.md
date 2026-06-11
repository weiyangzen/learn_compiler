# Research: sources/bpf-next/arch/arm64/include/asm/stacktrace/frame.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/stacktrace/frame.h`
Purpose: frame-record and frame-metadata format definition. It reserves meta types, defines `FRAME_META_TYPE_FINAL` and `FRAME_META_TYPE_PT_REGS`, and provides `struct frame_record` / `struct frame_record_meta`. Integration: shared contract between assembly entry code, `pt_regs`, and unwinder logic.
