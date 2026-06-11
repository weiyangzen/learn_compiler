# Research: sources/bpf-next/arch/arm64/include/asm/runtime-const.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/runtime-const.h`
Purpose: runtime code-patching infrastructure for embedding pointers/immediates into instruction streams. It emits placeholder instructions into dedicated sections (`runtime_ptr_*`, `runtime_shift_*`), then patches them via `runtime_const_fixup()` and performs PoU cache maintenance. Risk: forbidden in modules, endian-sensitive, and tightly coupled to exact instruction encodings (`movz/movk`, `lsr`).
