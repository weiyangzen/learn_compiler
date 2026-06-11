# Research: sources/bpf-next/arch/loongarch/include/asm/unwind_hints.h

Source group: `group-000748-9d07666d3c98`
Grouped report: `Docs/researches/groups/group-000748-9d07666d3c98_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/unwind_hints.h`
- Purpose/keys: exposes assembler and C unwind-hint macros mapping LoongArch frames to objtool/ORC metadata.
- Deps/role: used heavily in entry/stackframe asm and low-level C helpers that save/restore frames.
- Risks/notes: metadata-only file, but bad hints degrade unwinding/debuggability without obvious functional failure.
