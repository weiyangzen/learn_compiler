# Research: sources/bpf-next/include/linux/objtool.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/objtool.h`
- Purpose: objtool-facing annotation macros for unwind metadata, stack-frame exceptions, reachability markers, and unret validation hooks.
- Important symbols/config: under `CONFIG_OBJTOOL`, C and asm versions of `UNWIND_HINT`, `STACK_FRAME_NON_STANDARD`, `STACK_FRAME_NON_STANDARD_FP`, `ASM_REACHABLE`; when disabled they compile to no-ops. `VALIDATE_UNRET_BEGIN` depends on `CONFIG_NOINSTR_VALIDATION` and mitigation configs.
- Dependencies/integration: depends on `objtool_types.h` and annotate macros; these macros emit entries into special discard sections consumed by objtool during build-time analysis.
- Risks/study notes: these annotations directly affect ORC/unwind correctness and validation suppression; overusing `STACK_FRAME_NON_STANDARD` can hide real stack metadata bugs.
